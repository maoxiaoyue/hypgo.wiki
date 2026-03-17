# HypGo 框架 Wiki

> 一個支援 HTTP/3、HTTP/2 和插件架構的現代化 Go Web 框架

---

## 目錄

- [專案概覽](#專案概覽)
- [架構總覽](#架構總覽)
- [快速上手](#快速上手)
- [套件文件](#套件文件)
- [核心設計理念](#核心設計理念)
- [效能基準](#效能基準)
- [發展藍圖](#發展藍圖)
- [貢獻指南](#貢獻指南)

---

## 專案概覽

HypGo 是一個以高效能為首要目標設計的 Go Web 框架，原生支援 HTTP/1.1、HTTP/2 與 HTTP/3（QUIC）。不同於在現有框架上疊加 HTTP/3，HypGo 從核心架構開始即以多協議共存為前提設計，使各元件能夠無縫協作。

### 為什麼需要 HypGo？

跨境網路延遲是全球化應用的核心痛點。在實測中，從上海連接美國西岸伺服器的 API 回應時間可達 742ms，嚴重影響使用者體驗。導入 HTTP/3 後，同一場景的回應時間降至 198ms，改善幅度達 **73%**。

HypGo 的每個設計決策都源自真實的生產需求。

### 技術規格

| 項目 | 規格 |
|------|------|
| 語言 | Go 1.21+ |
| 模組路徑 | `github.com/maoxiaoyue/hypgo` |
| 支援協議 | HTTP/1.1、HTTP/2、HTTP/3（QUIC） |
| ORM | [Bun](https://bun.uptrace.dev/) |
| 設定格式 | YAML（Viper） |
| 授權 | MIT |

---

## 架構總覽

```
hypgo/
├── cmd/hyp/           # CLI 工具（專案生成、熱重載、Docker）
└── pkg/
    ├── server/        # HTTP 伺服器（HTTP/1.1、H2、H3 統一入口）
    ├── router/        # Radix Tree 路由器（含 LRU 快取）
    ├── context/       # 請求上下文（物件池、協議感知）
    ├── middleware/     # 內建中間件（CORS、Recovery、CSRF、Security）
    ├── logger/        # 結構化日誌（輪轉、彩色輸出）
    ├── config/        # 設定載入與驗證（Viper）
    ├── hidb/          # 資料庫抽象層（讀寫分離、連線池、插件）
    │   ├── mysql/     # MySQL / TiDB 方言
    │   ├── pg/        # PostgreSQL 方言
    │   └── cassandra/ # Cassandra 插件
    ├── websocket/     # WebSocket Hub（四協議、AES、HMAC、壓縮）
    └── json/          # 進階 JSON 驗證
```

### 請求生命週期

```
Client Request
     │
     ▼
  Server（偵測 HTTP/1.1 / H2 / H3）
     │
     ▼
  全域中間件鏈（CORS、Recovery、Logger…）
     │
     ▼
  Router.ServeHTTP（Radix Tree 查找 / LRU 快取命中）
     │
     ▼
  Group 中間件 + Route Handler
     │
     ▼
  Context（JSON / Protobuf / 檔案回應）
     │
     ▼
  ResponseWriter → Client
```

---

## 快速上手

### 安裝

```bash
# 安裝框架
go get -u github.com/maoxiaoyue/hypgo

# 安裝 CLI 工具（需要 $GOPATH/bin 在 $PATH 中）
go install github.com/maoxiaoyue/hypgo/cmd/hyp@latest
```

### 建立第一個專案

```bash
# 全棧專案（含前端）
hyp new myapp

# 純 API 專案
hyp api myapi

cd myapp
go mod tidy
hyp run          # 一般啟動
hyp run -w       # 熱重載模式
```

### 最小可執行範例

```go
package main

import (
    "github.com/maoxiaoyue/hypgo/pkg/config"
    "github.com/maoxiaoyue/hypgo/pkg/logger"
    "github.com/maoxiaoyue/hypgo/pkg/server"
    hypcontext "github.com/maoxiaoyue/hypgo/pkg/context"
)

func main() {
    cfg, _ := config.Load("config/config.yaml")
    log := logger.NewLogger()
    srv := server.New(cfg, log)

    r := srv.Router()
    r.GET("/ping", func(c *hypcontext.Context) {
        c.JSON(200, map[string]string{"message": "pong"})
    })

    srv.Start()
}
```

### 設定檔範例

```yaml
# config/config.yaml
server:
  protocol: http3   # http1 | http2 | http3 | auto
  addr: :8080
  tls:
    enabled: true
    cert_file: cert.pem
    key_file:  key.pem

database:
  driver: postgres
  dsn: "postgres://user:pass@localhost:5432/mydb"
  max_idle_conns: 10
  max_open_conns: 100

logger:
  level: info
  rotation:
    max_size: 100MB
    max_age: 7d
    max_backups: 5
```

---

## 套件文件

各套件均有獨立的 README，涵蓋完整 API 說明與範例：

| 套件 | 路徑 | 說明 |
|------|------|------|
| **server** | `pkg/server/` | HTTP 伺服器，支援 HTTP/1.1、H2、H3、TLS、優雅重啟 |
| **router** | `pkg/router/` | Radix Tree 路由，支援路由群組、中間件、LRU 快取 |
| **context** | `pkg/context/` | 請求上下文，物件池、協議感知、JSON/HTML/File 回應 |
| **middleware** | `pkg/middleware/` | CORS、Recovery、Logger、CSRF、Security Headers |
| **logger** | `pkg/logger/` | 結構化日誌，彩色輸出，日誌輪轉 |
| **config** | `pkg/config/` | YAML 設定載入，環境變數覆蓋，驗證 |
| **hidb** | `pkg/hidb/` | 資料庫抽象層，讀寫分離，連線池，Cassandra 插件 |
| **websocket** | `pkg/websocket/` | WebSocket Hub，四協議序列化，AES/HMAC 安全層 |
| **json** | `pkg/json/` | 進階 JSON 驗證，Schema 檢查 |

---

## 核心設計理念

### 1. 路由器 — Radix Tree + LRU 快取

`pkg/router` 使用壓縮前綴樹（Radix Tree）進行路由匹配，時間複雜度為 O(path length)，並搭配 LRU 快取加速靜態路由命中。

```go
r := router.New(
    router.WithCache(1000),     // LRU 快取大小
    router.WithMaxParams(10),   // 最大路由參數數
)

// 路由群組（中間件繼承）
api := r.NewGroup("/api/v1", authMiddleware)
api.GET("/users/:id", getUser)
api.GET("/files/*filepath", serveFile)  // CatchAll 路由
```

**支援的路由類型：**
- 靜態路由：`/api/health`
- 參數路由：`/users/:id`
- CatchAll 路由：`/static/*filepath`

### 2. Context — 物件池 + 協議感知

`pkg/context` 的 `Context` 同時實作 `context.Context` 介面，支援 HTTP/1.1、H2、H3，並透過 `sync.Pool` 減少 GC 壓力。

```go
// 框架內部自動管理池化，無需手動操作
func handler(c *hypcontext.Context) {
    // 讀取請求
    id := c.Param("id")
    name := c.Query("name")

    // 取得協議資訊
    protocol := c.Protocol() // "HTTP/1.1" | "HTTP/2" | "HTTP/3"

    // 回應
    c.JSON(200, map[string]any{"id": id, "name": name})
}
```

### 3. HiDB — 讀寫分離 + 插件系統

`pkg/hidb` 提供 Master-Replica 架構，使用 Lock-Free Round-Robin 分配讀取流量。

```go
db, _ := hidb.NewWithInterface(cfg, hidb.WithDialect(pg.New()))

// 讀取 → 自動路由至 Replica（無 Replica 時 fallback Master）
rows := db.ReadHypDB().NewSelect().Model(&users).Scan(ctx)

// 寫入 → 始終使用 Master
db.WriteHypDB().NewInsert().Model(&user).Exec(ctx)

// 交易
db.HypDBTransaction(ctx, func(ctx context.Context, tx bun.Tx) error {
    return tx.NewInsert().Model(&order).Scan(ctx)
})
```

### 4. WebSocket — 多協議 + 安全層

`pkg/websocket` 支援 JSON、Protobuf、FlatBuffers、MessagePack 四種序列化格式，可同時服務不同協議的客戶端，並提供 AES-256-GCM 加密與 HMAC-SHA256 簽名。

```go
config := websocket.DefaultConfig
config.Security = &websocket.SecurityConfig{
    AESKey:          aesKey,   // 32 bytes
    HMACKey:         hmacKey,
    SignThenEncrypt: true,
}

hub := websocket.NewHub(log, config)
go hub.Run(ctx)

// 廣播（每種 codec 最多序列化一次）
hub.PublishToChannel("news", msg)
```

```javascript
// 客戶端選擇序列化格式
const ws = new WebSocket("wss://example.com/ws", ["protobuf"]);
```

### 5. Logger — Printf-style + 結構化 KV

`pkg/logger` 同時支援 printf-style 格式字串與結構化 key-value 兩種模式：

```go
log := logger.NewLogger()

// Printf-style（含 % 格式動詞）
log.Info("Server started on %s", ":8080")
log.Error("Request failed: %v", err)

// 結構化 KV（不含 % 格式動詞）
log.Info("Request completed", "status", 200, "latency", "5ms")
```

---

## 效能基準

在 1000 個並發請求下的實測數據：

```
┌─────────────┬──────────┬────────────┬─────────────┐
│ 協議        │ 請求/秒   │ 延遲       │ 吞吐量      │
├─────────────┼──────────┼────────────┼─────────────┤
│ HTTP/1.1    │ 15,234   │ 65.7ms     │ 18.3 MB/s   │
│ HTTP/2      │ 45,821   │ 21.8ms     │ 55.1 MB/s   │
│ HTTP/3      │ 152,456  │  6.6ms     │ 183.2 MB/s  │
└─────────────┴──────────┴────────────┴─────────────┘
```

WebSocket 序列化格式在相同訊息下的 payload 大小比較：

| 格式 | 大小 | 特點 |
|------|------|------|
| JSON | ~130 bytes | 人類可讀，最大相容性 |
| MessagePack | ~113 bytes | 緊湊二進制 |
| Protobuf | ~74 bytes | 最小 payload |
| FlatBuffers | ~144 bytes | 零拷貝存取 |

---

## 發展藍圖

### V0.7（當前）✅
- HTTP/1.1、HTTP/2、HTTP/3 全協議支援
- Radix Tree 路由器 + LRU 快取
- Context 物件池
- HiDB 讀寫分離 + Cassandra 插件
- WebSocket 四協議（JSON、Protobuf、FlatBuffers、MessagePack）
- WebSocket AES-256-GCM 加密 + HMAC-SHA256 簽名
- Logger printf-style + 日誌輪轉
- CLI 工具（專案生成、熱重載、Docker）
- 內建中間件（CORS、Recovery、CSRF、Security）

### V1.0（進行中）🚧
- [ ] gRPC 整合
- [ ] 資料庫遷移工具
- [ ] 效能監控儀表板
- [ ] 分散式追蹤（OpenTelemetry）
- [ ] 斷路器（Circuit Breaker）

### V2.0（計劃中）📋
- [ ] CQRS 實作
- [ ] Kubernetes Operator
- [ ] 即時分析
- [ ] 邊緣運算支援
- [ ] 區塊鏈整合

---

## 貢獻指南

### 開發環境

```bash
# Clone 專案
git clone https://github.com/maoxiaoyue/hypgo.git
cd hypgo

# 安裝依賴
go mod tidy

# 執行所有測試
go test ./pkg/... -v

# 靜態分析
go vet ./pkg/...
```

### 分支策略

| 分支 | 用途 |
|------|------|
| `main` | 穩定版本，對應最新 release |
| `dev_YYYYMMDD_N` | 功能開發分支 |

### 提交規範

```
feat: 新增功能
fix: 修復 Bug
refactor: 重構（不影響行為）
test: 新增或修改測試
docs: 文件更新
```

### 回報問題

請至 [GitHub Issues](https://github.com/maoxiaoyue/hypgo/issues) 提交 Bug 報告或功能建議，並附上：
1. Go 版本（`go version`）
2. 作業系統
3. 最小可重現範例
4. 預期行為與實際行為

---

*由 台灣卯小月 用 ❤️ 製作 · [MIT License](https://github.com/maoxiaoyue/hypgo/blob/main/LICENSE)*
