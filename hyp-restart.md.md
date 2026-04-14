# hyp restart — 零停機重啟

執行零停機熱重啟。**僅支援 Unix 系統**。

## 用法

```bash
hyp restart
```

## 流程

```
1. 發送 SIGUSR2 訊號
2. Fork 新進程（傳遞 listener FD）
3. 新進程開始接受連線
4. 舊進程停止接受新連線
5. 舊進程等待進行中的請求完成（30 秒 timeout）
6. 舊進程退出
```

重啟期間不會斷線 — 新舊進程短暫重疊，確保連續服務。

## 限制

- **不支援 Windows** — Windows 無 SIGUSR2 訊號

## 相關命令

- [hyp run](hyp-run.md) — 啟動應用程式
- [hyp health](hyp-health.md) — 驗證重啟後的健康狀態
