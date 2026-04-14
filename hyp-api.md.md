# hyp api — 建立 API-only 專案

建立僅有 API 結構的 HypGo 專案，不含靜態檔案和前端模板。適合微服務和後端 API。

## 用法

```bash
hyp api <project-name>
```

## 範例

```bash
hyp api myapi && cd myapi && go mod tidy
hyp ai-rules    # 必要：生成 AI 配置檔
```

## 生成結構

```
myapi/
├── app/
│   ├── controllers/
│   ├── models/
│   └── services/
├── config/config.yaml
├── main.go
└── go.mod
```

## 與 `hyp new` 的差異

| 項目 | `hyp new` | `hyp api` |
|------|----------|----------|
| 靜態檔案（static/） | ✅ | ❌ |
| HTML 模板（templates/） | ✅ | ❌ |
| 歡迎頁面 | ✅ | ❌ |
| API 路由 | ✅ | ✅ |
| MVC 結構 | ✅ | ✅ |

## 相關命令

- [hyp new](hyp-new.md) — 全棧專案
- [hyp generate](hyp-generate.md) — 生成程式碼
