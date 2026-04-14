# hyp run — 啟動應用程式

在開發模式下啟動 HypGo 應用程式。

## 用法

```bash
hyp run
```

## 功能

- 啟動時自動執行 AutoSync，生成 `.hyp/context.yaml`
- 讀取 `app/config/config.yaml` 設定（協議、TLS、資料庫、日誌）
- 支援 HTTP/1.1、HTTP/2、HTTP/3 自動協商

## 相關命令

- [hyp restart](hyp-restart.md) — 零停機重啟
- [hyp context](hyp-context.md) — 手動生成 manifest
