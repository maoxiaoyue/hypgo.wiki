# hyp health — 健康檢查

檢查當前運行中的 HypGo 應用程式健康狀態。

## 用法

```bash
hyp health
```

## 檢查項目

- Server 狀態（running / shutting down / unreachable）
- 使用的協議（HTTP/1.1、HTTP/2、HTTP/3）
- 執行時間（uptime）
- 作用中的連線數

## 內部用途

`hyp restart` 內部使用此命令驗證新進程已就緒，才關閉舊進程。

## 相關命令

- [hyp run](hyp-run.md) — 啟動應用程式
- [hyp restart](hyp-restart.md) — 零停機重啟
