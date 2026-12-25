# 笔记服务 Elasticsearch 接入说明

本文整理 note-service 中与 Elasticsearch 相关的代码：配置、依赖注入、发布同步、关键词搜索和高亮。

客户端使用官方 SDK `github.com/elastic/go-elasticsearch/v7`（`v7.17.10`），对应 ES 7.17.6。索引名是 `notes`。搜索链路不使用 DTO，service 直接返回 `[]*entity.Note`。

## 调用关系

发布同步：

```text
发布笔记
  -> MySQL SavePublish
  -> ESNoteRepo.Save
  -> 写入 notes 索引
```

搜索高亮：

```text
GET /api/v1/notes/search?keyword=golang
  -> gateway NoteHandler.Search
  -> gRPC SearchNotes
  -> service.Search
  -> ESNoteRepo.Search
  -> 用高亮片段覆盖 title / content
```

| 步骤 | 文件 | 作用 |
|------|------|------|
| 配置 | `configs/config.yaml`、`pkg/config/config.go`、`pkg/esx/esx.go` | 读地址并创建 ES 客户端 |
| 注入 | `cmd/note/main.go` | Ping 后把 `ESNoteRepo` 注入 service |
| 同步 | `internal/note/service/service.go`、`internal/note/repo/es_repository.go` | 发布后写入 `notes` 索引 |
| 搜索 | gateway → gRPC → service → `ESNoteRepo.Search` | 按关键词查标题和正文 |
| 高亮 | `internal/note/repo/es_repository.go` | 用 ES 高亮片段覆盖 `title` / `content` |

## 1. ES 配置

### 1.1 YAML 配置

文件：`configs/config.yaml`

```yaml
elasticsearch:
  addresses:
    - http://127.0.0.1:9200
  username: ""
  password: ""
  cloud_id: ""
  api_key: ""
```

本地无认证集群只需要 `addresses`。`username`、`password`、`cloud_id`、`api_key` 留给认证集群或云服务。

### 1.2 配置结构

文件：`pkg/config/config.go`

```go
Elasticsearch esx.Config `mapstructure:"elasticsearch" yaml:"elasticsearch"`
```

默认值：

```go
v.SetDefault("elasticsearch.addresses", esx.DefaultConfig().Addresses)
v.SetDefault("elasticsearch.username", esx.DefaultConfig().Username)
v.SetDefault("elasticsearch.password", esx.DefaultConfig().Password)
v.SetDefault("elasticsearch.cloud_id", esx.DefaultConfig().CloudID)
v.SetDefault("elasticsearch.api_key", esx.DefaultConfig().APIKey)
```

### 1.3 客户端封装

文件：`pkg/esx/esx.go`

```go
type Config struct {
	Addresses []string `mapstructure:"addresses" yaml:"addresses"`
	Username  string   `mapstructure:"username" yaml:"username"`
	Password  string   `mapstructure:"password" yaml:"password"`
	CloudID   string   `mapstructure:"cloud_id" yaml:"cloud_id"`
	APIKey    string   `mapstructure:"api_key" yaml:"api_key"`
}

func DefaultConfig() Config {
	return Config{
		Addresses: []string{"http://127.0.0.1:9200"},
	}
}

func NewClient(cfg Config) (*elasticsearch.Client, error) {
	if len(cfg.Addresses) == 0 && cfg.CloudID == "" {
		cfg.Addresses = DefaultConfig().Addresses
	}
	return elasticsearch.NewClient(elasticsearch.Config{
		Addresses: cfg.Addresses,
		Username:  cfg.Username,
		Password:  cfg.Password,
		CloudID:   cfg.CloudID,
		APIKey:    cfg.APIKey,
	})
}

func Ping(ctx context.Context, client *elasticsearch.Client) error {
	res, err := client.Info(client.Info.WithContext(ctx))
	if err != nil {
		return err
	}
	defer res.Body.Close()
	if res.IsError() {
		return fmt.Errorf("es ping failed: status=%d", res.StatusCode)
	}
	return nil
}
```

### 1.4 启动时依赖注入

文件：`cmd/note/main.go`

```go
esClient, err := esx.NewClient(cfg.Elasticsearch)
if err != nil {
	log.Fatal("create elasticsearch client failed", zap.Error(err))
}
if err := esx.Ping(context.Background(), esClient); err != nil {
	log.Fatal("ping elasticsearch failed", zap.Error(err))
}

repo := noterepo.NewGormRepository(db, log)
esRepo := noterepo.NewESNoteRepo(esClient)
svc := noteservice.NewService(repo, esRepo)
```

启动流程：读取 `cfg.Elasticsearch` → 创建客户端 → Ping → 注入 `ESNoteRepo`。

## 2. 数据同步

发布成功写入 MySQL 后，立刻把笔记同步到 ES。

### 2.1 service 接口

文件：`internal/note/service/service.go`

```go
type NoteSearch interface {
	Save(ctx context.Context, note *entity.Note) error
	Search(ctx context.Context, keyword string) ([]*entity.Note, error)
}

func NewService(repo entity.Repository, search NoteSearch) *Service {
	return &Service{repo: repo, search: search}
}
```

### 2.2 发布后同步

文件：`internal/note/service/service.go`

```go
if err := s.repo.SavePublish(ctx, note, task); err != nil {
	return nil, err
}
if s.search != nil {
	if err := s.search.Save(ctx, note); err != nil {
		return nil, err
	}
}
```

### 2.3 写入 ES

文件：`internal/note/repo/es_repository.go`

```go
const noteIndex = "notes"

type ESNoteRepo struct {
	client *elasticsearch.Client
}

func NewESNoteRepo(client *elasticsearch.Client) *ESNoteRepo {
	return &ESNoteRepo{client: client}
}

func (r *ESNoteRepo) Save(ctx context.Context, note *entity.Note) error {
	body, err := json.Marshal(map[string]any{
		"id":        note.ID,
		"author_id": note.AuthorID,
		"title":     note.Title,
		"content":   note.Content,
		"status":    string(note.Status),
	})
	if err != nil {
		return err
	}
	res, err := r.client.Index(
		noteIndex,
		bytes.NewReader(body),
		r.client.Index.WithContext(ctx),
		r.client.Index.WithDocumentID(note.ID),
		r.client.Index.WithRefresh("true"),
	)
	if err != nil {
		return err
	}
	defer res.Body.Close()
	if res.IsError() {
		data, _ := io.ReadAll(res.Body)
		return fmt.Errorf("index note failed: %s", data)
	}
	return nil
}
```

同步字段：`id`、`author_id`、`title`、`content`、`status`。文档 ID 使用笔记 ID。`WithRefresh("true")` 让写入后立刻可搜。

## 3. ES 搜索

接口：

```http
GET /api/v1/notes/search?keyword=golang
```

### 3.1 路由

文件：`internal/gateway/router/note_routes.go`

`GET /notes/search` 必须写在 `GET /notes/:id` 前面，否则 `search` 会被当成笔记 ID。

```go
notes := v1.Group("/notes")
notes.POST("", noteHandler.Create)
notes.GET("/search", noteHandler.Search)
notes.GET("/:id", noteHandler.Get)
notes.POST("/publish", noteHandler.PublishNote)
notes.POST("/:id/audit", noteHandler.Audit)
```

### 3.2 网关

文件：`internal/gateway/handler/note_handler.go`

```go
func (h *NoteHandler) Search(c *gin.Context) {
	keyword := c.Query("keyword")
	if keyword == "" {
		httpx.Error(c, apperrors.InvalidArgument("invalid_request", "keyword is required"))
		return
	}
	resp, err := h.client.SearchNotes(outgoingContext(c), &notev1.SearchNotesRequest{Keyword: keyword})
	if err != nil {
		httpx.Error(c, apperrors.FromGRPC(err))
		return
	}
	httpx.OK(c, resp)
}
```

### 3.3 proto

文件：`api/proto/note/v1/note.proto`

```proto
rpc SearchNotes(SearchNotesRequest) returns (SearchNotesResponse);

message SearchNotesRequest {
  string keyword = 1;
}

message SearchNotesResponse {
  repeated NoteResponse notes = 1;
}
```

### 3.4 gRPC handler

文件：`internal/note/handler/server.go`

搜索结果不经过 DTO，直接把 `entity.Note` 转成 proto。高亮后的标题和正文会原样返回。

```go
func (s *Server) SearchNotes(ctx context.Context, req *notev1.SearchNotesRequest) (*notev1.SearchNotesResponse, error) {
	notes, err := s.svc.Search(ctx, req.GetKeyword())
	if err != nil {
		return nil, mapNoteError(err)
	}
	resp := make([]*notev1.NoteResponse, 0, len(notes))
	for _, note := range notes {
		resp = append(resp, &notev1.NoteResponse{
			Id:       note.ID,
			AuthorId: note.AuthorID,
			Title:    note.Title,
			Content:  note.Content,
			Status:   string(note.Status),
		})
	}
	return &notev1.SearchNotesResponse{Notes: resp}, nil
}
```

### 3.5 service

文件：`internal/note/service/service.go`

```go
func (s *Service) Search(ctx context.Context, keyword string) ([]*entity.Note, error) {
	keyword = strings.TrimSpace(keyword)
	if keyword == "" || s.search == nil {
		return nil, entity.ErrInvalidNote
	}
	return s.search.Search(ctx, keyword)
}
```

### 3.6 ES 查询

文件：`internal/note/repo/es_repository.go`

查询使用 `multi_match`，字段是 `title` 和 `content`。

```go
func (r *ESNoteRepo) Search(ctx context.Context, keyword string) ([]*entity.Note, error) {
	body, err := json.Marshal(map[string]any{
		"query": map[string]any{
			"multi_match": map[string]any{
				"query":  keyword,
				"fields": []string{"title", "content"},
			},
		},
		"highlight": map[string]any{
			"fields": map[string]any{
				"title":   map[string]any{},
				"content": map[string]any{},
			},
		},
	})
	if err != nil {
		return nil, err
	}
	res, err := r.client.Search(
		r.client.Search.WithContext(ctx),
		r.client.Search.WithIndex(noteIndex),
		r.client.Search.WithBody(bytes.NewReader(body)),
	)
	if err != nil {
		return nil, err
	}
	defer res.Body.Close()
	data, err := io.ReadAll(res.Body)
	if err != nil {
		return nil, err
	}
	if res.IsError() {
		return nil, fmt.Errorf("search note failed: %s", data)
	}

	var raw struct {
		Hits struct {
			Hits []struct {
				ID     string `json:"_id"`
				Source struct {
					ID       string `json:"id"`
					AuthorID string `json:"author_id"`
					Title    string `json:"title"`
					Content  string `json:"content"`
					Status   string `json:"status"`
				} `json:"_source"`
				Highlight map[string][]string `json:"highlight"`
			} `json:"hits"`
		} `json:"hits"`
	}
	if err := json.Unmarshal(data, &raw); err != nil {
		return nil, err
	}
	notes := make([]*entity.Note, 0, len(raw.Hits.Hits))
	for _, hit := range raw.Hits.Hits {
		id := hit.Source.ID
		if id == "" {
			id = hit.ID
		}
		title := hit.Source.Title
		content := hit.Source.Content
		if highlighted := firstHighlight(hit.Highlight, "title"); highlighted != "" {
			title = highlighted
		}
		if highlighted := firstHighlight(hit.Highlight, "content"); highlighted != "" {
			content = highlighted
		}
		notes = append(notes, &entity.Note{
			ID:       id,
			AuthorID: hit.Source.AuthorID,
			Title:    title,
			Content:  content,
			Status:   entity.NoteStatus(hit.Source.Status),
		})
	}
	return notes, nil
}
```

## 4. 高亮

搜索请求里带了 `highlight`，字段是 `title` 和 `content`。ES 默认高亮标签是 `<em>`。

解析结果时：

1. 先取 `_source` 里的原文
2. 如果 ES 返回了对应字段的高亮片段，就用高亮文本覆盖
3. 没有高亮时保留原文

文件：`internal/note/repo/es_repository.go`

```go
func firstHighlight(highlight map[string][]string, field string) string {
	if highlight == nil || len(highlight[field]) == 0 {
		return ""
	}
	return highlight[field][0]
}
```

搜索返回示例：

```json
{
  "title": "<em>golang</em> note",
  "content": "learn <em>golang</em>"
}
```

## 5. 相关文件

```text
configs/config.yaml
pkg/config/config.go
pkg/esx/esx.go
cmd/note/main.go
internal/note/repo/es_repository.go
internal/note/service/service.go
internal/note/handler/server.go
api/proto/note/v1/note.proto
internal/gateway/handler/note_handler.go
internal/gateway/router/note_routes.go
```

通用 `pkg/esx` 的模糊搜索、聚合示例见 `docs/elasticsearch.md`。
