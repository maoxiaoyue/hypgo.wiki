# HypGo 框架 Wiki

> 一個支援 HTTP/3、HTTP/2 和插件架構的現代化 Go Web 框架

---

## 目錄

- [專案概覽](#專案概覽)
- [架構總覽](#架構總覽)
- [核心設計理念](#核心設計理念)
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
| `dev_YYYYMMDD_NAME` | 功能開發分支 |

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

