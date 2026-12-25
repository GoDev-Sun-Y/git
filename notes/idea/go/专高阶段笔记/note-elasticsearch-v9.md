# 笔记搜索 Elasticsearch v9 完整实现

本文整理 product-service 中笔记同步、搜索和高亮的 v9 实现过程。客户端使用官方 SDK `github.com/elastic/go-elasticsearch/v9`（当前版本 `v9.6.0`），调用方式是 typed client：`elasticsearch.NewTyped`。

索引名是 `2407a-note`。搜索接口是：

```http
GET /api/v1/products/search?title=邱鑫彬
```

v7 版本代码仍保留在 `internal/product/repo/es_repository.go`。当前 `cmd/product/main.go` 启动时注入的是 v9 仓储。

## 调用关系

发布同步：

```text
POST /api/v1/products/grass
  -> gateway GrassAdd
  -> gRPC CreateNote
  -> service.CreateGrassNote
  -> MySQL 写入笔记
  -> Kafka 发送审核
  -> ESNoteRepositoryV9.NoteEsSave
  -> 写入 2407a-note
```

搜索高亮：

```text
GET /api/v1/products/search?title=关键词
  -> gateway ProductHandler.Search
  -> gRPC SearchNote
  -> service.SearchNote
  -> ESNoteRepositoryV9.NoteSearch
  -> typed Search + Highlight
  -> 用高亮片段覆盖 title / content
```

| 步骤 | 文件 | 作用 |
|------|------|------|
| 依赖 | `go.mod` | 引入 `go-elasticsearch/v9` |
| 配置 | `configs/config.yaml`、`pkg/config/config.go`、`pkg/esx/esx.go` | 读取 ES 地址 |
| 协议 | `api/proto/product/v1/product.proto` | 定义 `SearchNote` |
| 注入 | `cmd/product/main.go` | 创建 v9 client，Ping 后注入仓储 |
| 同步 | `internal/product/service/service.go`、`internal/product/repo/es_repository_v9.go` | 发布后写入 ES |
| 搜索 | gateway → gRPC → service → `NoteSearch` | 按标题搜索并高亮 |

## 1. 安装 v9 依赖

```bash
go get github.com/elastic/go-elasticsearch/v9@latest
go mod tidy
```

`go.mod` 中会同时保留 v7 和 v9：

```go
github.com/elastic/go-elasticsearch/v7 v7.17.10
github.com/elastic/go-elasticsearch/v9 v9.6.0
```

v9 推荐写法：

```go
es, err := elasticsearch.NewTyped(
    elasticsearch.WithAddresses("http://127.0.0.1:9200"),
)
```

搜索使用 typed API 和 `esdsl` 构造器：

```go
res, err := es.Search().
    Index("2407a-note").
    Query(esdsl.NewMatchQuery("title", "golang")).
    Do(ctx)
```

## 2. ES 配置

文件：`configs/config.yaml`

```yaml
elasticsearch:
  addresses:
    - http://101.96.231.21:9200
  username: ""
  password: ""
  cloud_id: ""
  api_key: ""
```

文件：`pkg/config/config.go`

```go
Elasticsearch esx.Config `mapstructure:"elasticsearch" yaml:"elasticsearch"`
```

文件：`pkg/esx/esx.go`

这里只复用配置结构，不改 `esx` 内部实现。

```go
type Config struct {
	Addresses []string `mapstructure:"addresses" yaml:"addresses"`
	Username  string   `mapstructure:"username" yaml:"username"`
	Password  string   `mapstructure:"password" yaml:"password"`
	CloudID   string   `mapstructure:"cloud_id" yaml:"cloud_id"`
	APIKey    string   `mapstructure:"api_key" yaml:"api_key"`
}
```

## 3. proto 定义

文件：`api/proto/product/v1/product.proto`

```proto
rpc SearchNote(SearchNoteRequest) returns(SearchNoteResponse);

message SearchNoteRequest{
  string title = 1;
}

message EsNote {
  int64 id = 1;
  string title = 2;
  string content = 3;
}

message SearchNoteResponse{
  repeated EsNote list = 1;
}
```

修改 proto 后执行：

```bash
make proto
```

## 4. 仓储接口

文件：`internal/product/entity/es.go`

```go
package entity

import (
	"context"
	productv1 "github.com/BwCloudWeGo/bw-cli/api/gen/product/v1"
	dbmodel "github.com/BwCloudWeGo/bw-cli/internal/product/model"
)

type NoteEsSearch interface {
	NoteEsSave(ctx context.Context, note *dbmodel.Note) error
	NoteSearch(ctx context.Context, req *productv1.SearchNoteRequest) ([]*productv1.EsNote, error)
}
```

## 5. 创建 v9 客户端并注入

文件：`internal/product/repo/es_repository_v9.go`

```go
func NewESV9Client(cfg esx.Config) (*elasticsearch.TypedClient, error) {
	opts := make([]elasticsearch.Option, 0, 4)
	if len(cfg.Addresses) > 0 {
		opts = append(opts, elasticsearch.WithAddresses(cfg.Addresses...))
	}
	if cfg.Username != "" {
		opts = append(opts, elasticsearch.WithBasicAuth(cfg.Username, cfg.Password))
	}
	if cfg.APIKey != "" {
		opts = append(opts, elasticsearch.WithAPIKey(cfg.APIKey))
	}
	if cfg.CloudID != "" {
		opts = append(opts, elasticsearch.WithCloudID(cfg.CloudID))
	}
	return elasticsearch.NewTyped(opts...)
}

func PingESV9(ctx context.Context, client *elasticsearch.TypedClient) error {
	_, err := client.Info().Do(ctx)
	return err
}

func NewESNoteRepositoryV9(client *elasticsearch.TypedClient, logger *zap.Logger) *ESNoteRepositoryV9 {
	return &ESNoteRepositoryV9{
		Client: client,
		log:    logger,
	}
}
```

文件：`cmd/product/main.go`

```go
//ES连接，使用官方 go-elasticsearch v9 typed client

esClient, err := productrepo.NewESV9Client(cfg.Elasticsearch)
if err != nil {
	fmt.Println("es 客户端初始化失败", zap.Error(err))
	return
}
err = productrepo.PingESV9(context.Background(), esClient)
if err != nil {
	fmt.Println("es 连接失败", zap.Error(err))
	return
}
fmt.Println("es 连接成功")

repo := productrepo.NewGormRepository(db, log)
esRepo := productrepo.NewESNoteRepositoryV9(esClient, log)
svc := productservice.NewService(repo, log, productService, esRepo)
```

启动顺序：读取配置 → `NewESV9Client` → `PingESV9` → 注入 `ESNoteRepositoryV9`。

## 6. 发布后同步到 ES

文件：`internal/product/service/service.go`

笔记写入 MySQL、发送 Kafka 之后，同步到 ES：

```go
// 同步到es
err = s.es.NoteEsSave(ctx, note)
if err != nil {
	return nil, err
}
```

文件：`internal/product/repo/es_repository.go`

索引名定义在这里，v9 仓储直接复用：

```go
const noteIndex = "2407a-note"
```

文件：`internal/product/repo/es_repository_v9.go`

```go
func (e *ESNoteRepositoryV9) NoteEsSave(ctx context.Context, note *dbmodel.Note) error {
	_, err := e.Client.Index(noteIndex).
		Id(strconv.FormatInt(note.ID, 10)).
		Document(map[string]any{
			"id":      note.ID,
			"title":   note.Title,
			"content": note.Content,
		}).
		Refresh(refresh.True).
		Do(ctx)
	return err
}
```

同步字段：`id`、`title`、`content`。文档 ID 使用笔记 ID。`refresh.True` 让写入后立刻可搜。

## 7. v9 搜索和高亮

文件：`internal/product/repo/es_repository_v9.go`

完整仓储代码：

```go
package repo

import (
	"context"
	"encoding/json"
	"strconv"

	productv1 "github.com/BwCloudWeGo/bw-cli/api/gen/product/v1"
	"github.com/BwCloudWeGo/bw-cli/internal/product/entity"
	dbmodel "github.com/BwCloudWeGo/bw-cli/internal/product/model"
	"github.com/BwCloudWeGo/bw-cli/pkg/esx"
	"github.com/elastic/go-elasticsearch/v9"
	"github.com/elastic/go-elasticsearch/v9/typedapi/esdsl"
	"github.com/elastic/go-elasticsearch/v9/typedapi/types"
	"github.com/elastic/go-elasticsearch/v9/typedapi/types/enums/refresh"
	"go.uber.org/zap"
)

// ESNoteRepositoryV9 使用官方 go-elasticsearch v9 typed client 读写笔记。
type ESNoteRepositoryV9 struct {
	Client *elasticsearch.TypedClient
	log    *zap.Logger
}

func NewESV9Client(cfg esx.Config) (*elasticsearch.TypedClient, error) {
	opts := make([]elasticsearch.Option, 0, 4)
	if len(cfg.Addresses) > 0 {
		opts = append(opts, elasticsearch.WithAddresses(cfg.Addresses...))
	}
	if cfg.Username != "" {
		opts = append(opts, elasticsearch.WithBasicAuth(cfg.Username, cfg.Password))
	}
	if cfg.APIKey != "" {
		opts = append(opts, elasticsearch.WithAPIKey(cfg.APIKey))
	}
	if cfg.CloudID != "" {
		opts = append(opts, elasticsearch.WithCloudID(cfg.CloudID))
	}
	return elasticsearch.NewTyped(opts...)
}

func PingESV9(ctx context.Context, client *elasticsearch.TypedClient) error {
	_, err := client.Info().Do(ctx)
	return err
}

func NewESNoteRepositoryV9(client *elasticsearch.TypedClient, logger *zap.Logger) *ESNoteRepositoryV9 {
	return &ESNoteRepositoryV9{
		Client: client,
		log:    logger,
	}
}

func (e *ESNoteRepositoryV9) NoteSearch(ctx context.Context, req *productv1.SearchNoteRequest) ([]*productv1.EsNote, error) {
	res, err := e.Client.Search().
		Index(noteIndex).
		Query(esdsl.NewMatchQuery("title", req.GetTitle())).
		Highlight(esdsl.NewHighlight().
			Fields([]map[string]types.HighlightField{
				{"title": {}},
				{"content": {}},
			}).
			PreTags("<em>").
			PostTags("</em>")).
		Do(ctx)
	if err != nil {
		return nil, err
	}

	notes := make([]*productv1.EsNote, 0, len(res.Hits.Hits))
	for _, hit := range res.Hits.Hits {
		var doc struct {
			ID      int64  `json:"id"`
			Title   string `json:"title"`
			Content string `json:"content"`
		}
		if len(hit.Source_) > 0 {
			if err := json.Unmarshal(hit.Source_, &doc); err != nil {
				return nil, err
			}
		}
		if doc.ID == 0 && hit.Id_ != nil {
			doc.ID, _ = strconv.ParseInt(*hit.Id_, 10, 64)
		}
		title := doc.Title
		content := doc.Content
		if highlighted := firstHighlight(hit.Highlight, "title"); highlighted != "" {
			title = highlighted
		}
		if highlighted := firstHighlight(hit.Highlight, "content"); highlighted != "" {
			content = highlighted
		}
		notes = append(notes, &productv1.EsNote{
			Id:      doc.ID,
			Title:   title,
			Content: content,
		})
	}
	return notes, nil
}

func (e *ESNoteRepositoryV9) NoteEsSave(ctx context.Context, note *dbmodel.Note) error {
	_, err := e.Client.Index(noteIndex).
		Id(strconv.FormatInt(note.ID, 10)).
		Document(map[string]any{
			"id":      note.ID,
			"title":   note.Title,
			"content": note.Content,
		}).
		Refresh(refresh.True).
		Do(ctx)
	return err
}

var _ entity.NoteEsSearch = (*ESNoteRepositoryV9)(nil)
```

高亮辅助函数在 `internal/product/repo/es_repository.go`，v9 直接复用：

```go
func firstHighlight(highlight map[string][]string, field string) string {
	if highlight == nil || len(highlight[field]) == 0 {
		return ""
	}
	return highlight[field][0]
}
```

处理规则：

1. 先取 `_source` 原文
2. 如果 ES 返回了对应字段的高亮片段，就用高亮文本覆盖
3. 没有高亮时保留原文
4. 高亮标签是 `<em>` 和 `</em>`

## 8. service 返回搜索结果

文件：`internal/product/service/service.go`

```go
type Service struct {
	repo      entity.Repository
	log       *zap.Logger
	publisher NotePublisher
	es        entity.NoteEsSearch
}

func NewService(repo entity.Repository, log *zap.Logger, publisher NotePublisher, es entity.NoteEsSearch) *Service {
	if log == nil {
		log = zap.NewNop()
	}
	return &Service{repo: repo, log: log, publisher: publisher, es: es}
}

func (s *Service) SearchNote(ctx context.Context, req *productv1.SearchNoteRequest) (*productv1.SearchNoteResponse, error) {
	search, err := s.es.NoteSearch(ctx, req)
	if err != nil {
		return nil, err
	}
	return &productv1.SearchNoteResponse{
		List: search,
	}, nil
}
```

## 9. gRPC handler 返回结果

文件：`internal/product/handler/server.go`

```go
func (s *Server) SearchNote(ctx context.Context, req *productv1.SearchNoteRequest) (*productv1.SearchNoteResponse, error) {
	resp, err := s.svc.SearchNote(ctx, req)
	if err != nil {
		return nil, mapProductError(err)
	}
	return resp, nil
}
```

## 10. 网关接口

文件：`internal/gateway/request/product_request.go`

```go
type SearchNoteRequest struct {
	Title string `json:"title" form:"title"`
}
```

文件：`internal/gateway/handler/product_handler.go`

```go
func (h *ProductHandler) Search(c *gin.Context) {
	var req request.SearchNoteRequest
	if err := c.ShouldBindQuery(&req); err != nil {
		httpx.Error(c, apperrors.InvalidArgument("参数缺失", err.Error()))
		return
	}

	resp, err := h.client.SearchNote(outgoingContext(c), &productv1.SearchNoteRequest{
		Title: req.Title,
	})
	if err != nil {
		httpx.Error(c, apperrors.FromGRPC(err))
		return
	}
	httpx.OK(c, resp)
}
```

文件：`internal/gateway/router/product_routes.go`

`GET /products/search` 必须写在 `GET /products/:id` 前面，否则 `search` 会被当成商品 ID。

```go
routes.GET("/:id", productHandler.Get)
routes.POST("/add", productHandler.Add)
routes.GET("/list", productHandler.GoodsList)
routes.GET("/show", productHandler.GoodsShow)
routes.POST("/grass", productHandler.GrassAdd)
routes.GET("/search", productHandler.Search)
```

当前路由里 `GET /:id` 写在 `/search` 前面。如果搜索请求被当成 ID 查询，需要把 `/search` 挪到 `/:id` 之前。

## 11. 单测

文件：`internal/product/repo/es_repository_v9_test.go`

```go
package repo

import (
	"context"
	"encoding/json"
	"io"
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/elastic/go-elasticsearch/v9"
	"github.com/stretchr/testify/require"
	"go.uber.org/zap"

	productv1 "github.com/BwCloudWeGo/bw-cli/api/gen/product/v1"
)

func TestNoteSearchV9ReturnsHighlight(t *testing.T) {
	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("X-Elastic-Product", "Elasticsearch")
		if r.Method == http.MethodGet {
			_, _ = w.Write([]byte(`{"version":{"number":"7.17.6"}}`))
			return
		}

		body, err := io.ReadAll(r.Body)
		if err != nil {
			http.Error(w, err.Error(), http.StatusBadRequest)
			return
		}
		var query map[string]any
		if err := json.Unmarshal(body, &query); err != nil {
			http.Error(w, err.Error(), http.StatusBadRequest)
			return
		}
		if _, ok := query["query"]; !ok {
			http.Error(w, "missing query", http.StatusBadRequest)
			return
		}

		_, _ = w.Write([]byte(`{
			"hits": {
				"total": {"value": 1},
				"hits": [{
					"_id": "12",
					"_index": "2407a-note",
					"_score": 1.2,
					"_source": {"id": 12, "title": "golang note", "content": "learn golang"},
					"highlight": {
						"title": ["<em>golang</em> note"],
						"content": ["learn <em>golang</em>"]
					}
				}]
			}
		}`))
	}))
	defer server.Close()

	client, err := elasticsearch.NewTyped(elasticsearch.WithAddresses(server.URL))
	require.NoError(t, err)

	notes, err := NewESNoteRepositoryV9(client, zap.NewNop()).NoteSearch(context.Background(), &productv1.SearchNoteRequest{
		Title: "golang",
	})
	require.NoError(t, err)
	require.Len(t, notes, 1)
	require.Equal(t, int64(12), notes[0].Id)
	require.Equal(t, "<em>golang</em> note", notes[0].Title)
	require.Equal(t, "learn <em>golang</em>", notes[0].Content)
}
```

运行：

```bash
go test ./internal/product/repo -run TestNoteSearchV9ReturnsHighlight -count=1
```

## 12. 启动和调用

先启动 product-service 和 gateway，再搜索：

```bash
go run ./cmd/product
go run ./cmd/gateway
```

```bash
curl -G 'http://127.0.0.1:8080/api/v1/products/search' --data-urlencode 'title=邱鑫彬'
```

命中后，标题中的关键词会带上 `<em>`：

```text
id=6 title=<em>邱</em><em>鑫</em><em>彬</em>有女朋 content=很漂亮
```

## 13. 相关文件

```text
go.mod
configs/config.yaml
pkg/config/config.go
pkg/esx/esx.go
api/proto/product/v1/product.proto
cmd/product/main.go
internal/product/entity/es.go
internal/product/repo/es_repository.go
internal/product/repo/es_repository_v9.go
internal/product/repo/es_repository_v9_test.go
internal/product/service/service.go
internal/product/handler/server.go
internal/gateway/request/product_request.go
internal/gateway/handler/product_handler.go
internal/gateway/router/product_routes.go
```
