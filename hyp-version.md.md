# hyp version — 版本資訊

印出 HypGo CLI 的版本與建構資訊。

## 用法

```bash
hyp version
hyp -v
hyp --version
```

## 輸出範例

```
HypGo 0.8.1-alpha
  Build Time: 2026/04/01
  Git Commit: abc1234
  Go Version: go1.26.1
  OS/Arch: windows/amd64
```

## `hyp -v` vs `hyp version`

| 命令 | 輸出 |
|------|------|
| `hyp -v` | 一行簡短版本 |
| `hyp version` | 完整版本 + 建構資訊 |
