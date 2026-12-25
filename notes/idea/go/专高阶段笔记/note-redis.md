# 笔记服务 Redis 依赖注入说明

本文整理 `bw-cli 2` 中 note-service 连接 Redis 的完整过程。Redis 客户端在启动时创建，再通过构造函数注入到 service。service 只依赖 `StatusCache` 接口，不直接创建 Redis 连接。

本地 Redis 地址是 `127.0.0.1:6379`。客户端封装在 `pkg/redisx`，底层 SDK 是 `github.com/redis/go-redis/v9`。

## 调用关系

```text
启动 note-service
  -> 读取 configs/config.yaml 的 redis 配置
  -> redisx.NewClient
  -> redisx.Ping
  -> NewRedisStatusCache(redisClient, keyPrefix)
  -> NewService(repo, auditPublisher, cache)
```

审核写缓存：

```text
Kafka 审核消费者
  -> service.Audit
  -> 更新 MySQL / MongoDB 状态
  -> cache.SetNoteStatus
  -> Redis key: xiaolanshu:note:status:<noteID>
```

查询读缓存：

```text
GetNote
  -> service.Get
  -> 先查数据库
  -> cache.GetNoteStatus
  -> 命中后覆盖 status / remark
```

| 步骤 | 文件 | 作用 |
|------|------|------|
| 配置 | `configs/config.yaml`、`pkg/config/config.go`、`pkg/redisx/redisx.go` | 读取 Redis 地址并创建客户端 |
| 注入 | `cmd/note/main.go` | Ping 成功后把缓存实现注入 service |
| 接口 | `internal/note/service/service.go` | service 只依赖 `StatusCache` |
| 实现 | `internal/note/service/redis_cache.go` | 用 Redis 读写审核状态 |
| 使用 | `internal/note/service/service.go` | 审核后写缓存，查询时读缓存 |

## 1. Redis 配置

文件：`configs/config.yaml`

```yaml
redis:
  addr: 127.0.0.1:6379
  username: ""
  password: ""
  db: 0
  pool_size: 10
  dial_timeout: 5s
  read_timeout: 3s
  write_timeout: 3s
  lock:
    key_prefix: xiaolanshu
    default_ttl: 30s
```

文件：`pkg/config/config.go`

```go
Redis redisx.Config `mapstructure:"redis" yaml:"redis"`
```

默认值：

```go
v.SetDefault("redis.addr", redisx.DefaultConfig().Addr)
v.SetDefault("redis.username", redisx.DefaultConfig().Username)
v.SetDefault("redis.password", redisx.DefaultConfig().Password)
v.SetDefault("redis.db", redisx.DefaultConfig().DB)
v.SetDefault("redis.pool_size", redisx.DefaultConfig().PoolSize)
v.SetDefault("redis.dial_timeout", redisx.DefaultConfig().DialTimeout)
v.SetDefault("redis.read_timeout", redisx.DefaultConfig().ReadTimeout)
v.SetDefault("redis.write_timeout", redisx.DefaultConfig().WriteTimeout)
v.SetDefault("redis.lock.key_prefix", redisx.DefaultConfig().Lock.KeyPrefix)
v.SetDefault("redis.lock.default_ttl", redisx.DefaultConfig().Lock.DefaultTTL)
```

## 2. Redis 客户端封装

文件：`pkg/redisx/redisx.go`

```go
type Config struct {
	Addr         string        `mapstructure:"addr" yaml:"addr"`
	Username     string        `mapstructure:"username" yaml:"username"`
	Password     string        `mapstructure:"password" yaml:"password"`
	DB           int           `mapstructure:"db" yaml:"db"`
	PoolSize     int           `mapstructure:"pool_size" yaml:"pool_size"`
	DialTimeout  time.Duration `mapstructure:"dial_timeout" yaml:"dial_timeout"`
	ReadTimeout  time.Duration `mapstructure:"read_timeout" yaml:"read_timeout"`
	WriteTimeout time.Duration `mapstructure:"write_timeout" yaml:"write_timeout"`
	Lock         LockConfig    `mapstructure:"lock" yaml:"lock"`
}

func DefaultConfig() Config {
	return Config{
		Addr:         "127.0.0.1:6379",
		DB:           0,
		PoolSize:     10,
		DialTimeout:  5 * time.Second,
		ReadTimeout:  3 * time.Second,
		WriteTimeout: 3 * time.Second,
		Lock: LockConfig{
			KeyPrefix:  "xiaolanshu",
			DefaultTTL: 30 * time.Second,
		},
	}
}

func NewClient(cfg Config) *redis.Client {
	cfg = cfg.Normalize()
	return redis.NewClient(&redis.Options{
		Addr:         cfg.Addr,
		Username:     cfg.Username,
		Password:     cfg.Password,
		DB:           cfg.DB,
		PoolSize:     cfg.PoolSize,
		DialTimeout:  cfg.DialTimeout,
		ReadTimeout:  cfg.ReadTimeout,
		WriteTimeout: cfg.WriteTimeout,
	})
}

func Ping(ctx context.Context, client *redis.Client) error {
	return client.Ping(ctx).Err()
}
```

## 3. 启动时依赖注入

文件：`cmd/note/main.go`

启动流程：创建客户端 → Ping → 注入缓存 → 注入 service。

```go
redisClient := redisx.NewClient(cfg.Redis)
redisTimeout := cfg.Redis.DialTimeout
if redisTimeout <= 0 {
	redisTimeout = 5 * time.Second
}
redisCtx, cancelRedis := context.WithTimeout(context.Background(), redisTimeout)
err = redisx.Ping(redisCtx, redisClient)
cancelRedis()
if err != nil {
	log.Fatal("ping redis failed", zap.Error(err))
}

defer redisClient.Close()

svc := noteservice.NewService(
	noterepo.NewDualRepository(mysqlRepo, mongodbRepo),
	noteservice.NewKafkaAuditPublisher(producer),
	noteservice.NewRedisStatusCache(redisClient, cfg.Redis.Lock.KeyPrefix),
)
```

这里的依赖注入是：

1. `main` 负责创建 `*redis.Client`
2. `NewRedisStatusCache` 接收已经连上的客户端
3. `NewService` 接收 `StatusCache` 接口
4. service 不自己 `new` Redis 客户端

## 4. service 只依赖缓存接口

文件：`internal/note/service/service.go`

```go
// StatusCache 缓存笔记审核结果。service 只依赖这个接口。
type StatusCache interface {
	GetNoteStatus(ctx context.Context, noteID string) (status entity.NoteStatus, remark string, ok bool, err error)
	SetNoteStatus(ctx context.Context, noteID string, status entity.NoteStatus, remark string) error
}

type Service struct {
	repo  entity.Repository
	audit AuditPublisher
	cache StatusCache
}

func NewService(repo entity.Repository, audit AuditPublisher, cache StatusCache) *Service {
	return &Service{repo: repo, audit: audit, cache: cache}
}
```

查询时读缓存：

```go
func (s *Service) Get(ctx context.Context, id string) (*dto.NoteDTO, error) {
	note, err := s.repo.FindByID(ctx, id)
	if err != nil {
		return nil, err
	}
	if s.cache != nil {
		status, remark, ok, cacheErr := s.cache.GetNoteStatus(ctx, note.ID)
		if cacheErr == nil && ok {
			note.Status = status
			note.Remark = remark
		}
	}
	return dto.FromNote(note), nil
}
```

审核后写缓存：

```go
func (s *Service) Audit(ctx context.Context, noteID string) error {
	note, err := s.repo.FindByID(ctx, noteID)
	if err != nil {
		return err
	}
	now := time.Now().UTC()
	if strings.Contains(note.Title, "违规") {
		note.Status = entity.NoteStatusRejected
		note.Remark = "标题包含违规"
		note.PublishedAt = nil
	} else {
		note.Status = entity.NoteStatusPublished
		note.Remark = "审核通过"
		if note.PublishedAt == nil {
			note.PublishedAt = &now
		}
	}
	note.UpdatedAt = now
	if err := s.repo.Save(ctx, note); err != nil {
		return err
	}
	if s.cache == nil {
		return nil
	}
	return s.cache.SetNoteStatus(ctx, note.ID, note.Status, note.Remark)
}
```

## 5. Redis 缓存实现

文件：`internal/note/service/redis_cache.go`

```go
package service

import (
	"context"
	"errors"
	"strings"
	"time"

	"github.com/redis/go-redis/v9"

	"github.com/BwCloudWeGo/bw-cli/internal/note/entity"
)

type redisStatusCache struct {
	client *redis.Client
	prefix string
	ttl    time.Duration
}

// NewRedisStatusCache 用已经连上的 Redis 客户端缓存审核状态。
func NewRedisStatusCache(client *redis.Client, prefix string) StatusCache {
	if prefix == "" {
		prefix = "xiaolanshu"
	}
	return &redisStatusCache{client: client, prefix: prefix, ttl: 24 * time.Hour}
}

func (c *redisStatusCache) key(noteID string) string {
	return c.prefix + ":note:status:" + noteID
}

func (c *redisStatusCache) GetNoteStatus(ctx context.Context, noteID string) (entity.NoteStatus, string, bool, error) {
	value, err := c.client.Get(ctx, c.key(noteID)).Result()
	if errors.Is(err, redis.Nil) {
		return "", "", false, nil
	}
	if err != nil {
		return "", "", false, err
	}
	status, remark, _ := strings.Cut(value, "|")
	return entity.NoteStatus(status), remark, true, nil
}

func (c *redisStatusCache) SetNoteStatus(ctx context.Context, noteID string, status entity.NoteStatus, remark string) error {
	return c.client.Set(ctx, c.key(noteID), string(status)+"|"+remark, c.ttl).Err()
}
```

缓存规则：

1. key 格式：`xiaolanshu:note:status:<noteID>`
2. value 格式：`<status>|<remark>`
3. 过期时间：24 小时
4. Redis 没有这个 key 时返回 `ok=false`，查询继续使用数据库结果

## 6. 单测里的接口替换

文件：`internal/note/service/service_test.go`

单测不连真实 Redis，而是注入内存实现。这正是依赖注入的好处：service 只认 `StatusCache` 接口。

```go
type memoryStatusCache struct {
	status entity.NoteStatus
	remark string
	ok     bool
}

func (c *memoryStatusCache) GetNoteStatus(context.Context, string) (entity.NoteStatus, string, bool, error) {
	return c.status, c.remark, c.ok, nil
}

func (c *memoryStatusCache) SetNoteStatus(_ context.Context, _ string, status entity.NoteStatus, remark string) error {
	c.status = status
	c.remark = remark
	c.ok = true
	return nil
}

func TestGetUsesCachedAuditStatus(t *testing.T) {
	repo := newMemoryNoteRepo()
	cache := &memoryStatusCache{status: entity.NoteStatusRejected, remark: "标题包含违规", ok: true}
	svc := service.NewService(repo, nil, cache)
	created, err := svc.Create(context.Background(), dto.CreateNoteCommand{
		AuthorID: "user-1",
		Title:    "待审核",
		Content:  "正文",
	})
	require.NoError(t, err)

	found, err := svc.Get(context.Background(), created.ID)

	require.NoError(t, err)
	require.Equal(t, entity.NoteStatusRejected, found.Status)
	require.Equal(t, "标题包含违规", found.Remark)
}
```

## 7. 启动和检查

先确认 Redis 可连通：

```bash
redis-cli -h 127.0.0.1 -p 6379 ping
```

正常会返回：

```text
PONG
```

启动 note-service：

```bash
go run ./cmd/note
```

审核完成后可以查看缓存：

```bash
redis-cli GET xiaolanshu:note:status:<noteID>
```

返回示例：

```text
PUBLISHED|审核通过
```

或：

```text
REJECTED|标题包含违规
```

## 8. 相关文件

```text
configs/config.yaml
pkg/config/config.go
pkg/redisx/redisx.go
cmd/note/main.go
internal/note/service/service.go
internal/note/service/redis_cache.go
internal/note/service/service_test.go
```

通用 Redis 客户端和分布式锁示例见 `docs/toolkit.md`。
