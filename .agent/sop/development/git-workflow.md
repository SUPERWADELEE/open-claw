# Git Workflow

> Git 工作流程規範

---

## Branch 策略

```
main
 │
 ├── develop (可選，視團隊需求)
 │    │
 │    ├── feature/功能名稱
 │    │
 │    ├── bugfix/問題描述
 │    │
 │    └── hotfix/緊急修復
 │
 └── release/v1.0.0 (可選)
```

### Branch 命名

| 類型 | 格式 | 範例 |
|-----|------|-----|
| 功能 | `feature/簡短描述` | `feature/user-auth` |
| 修復 | `bugfix/簡短描述` | `bugfix/login-error` |
| 熱修 | `hotfix/簡短描述` | `hotfix/critical-bug` |

---

## Commit 規範

### 格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type 清單

| Type | 說明 |
|------|-----|
| `feat` | 新功能 |
| `fix` | Bug 修復 |
| `docs` | 文檔變更 |
| `style` | 格式調整（不影響程式碼邏輯） |
| `refactor` | 重構（不是新功能也不是修 bug） |
| `test` | 測試相關 |
| `chore` | 建置/工具變更 |

### 範例

```
feat(auth): 新增 Google OAuth 登入

- 實作 Google OAuth 2.0 流程
- 新增 callback 處理
- 更新使用者模型支援第三方登入

Closes #123
```

---

## Pull Request 流程

### PR 標題格式

```
[Type] 簡短描述
```

範例：`[Feature] 新增使用者認證功能`

### PR 內容模板

```markdown
## 變更說明
簡述這個 PR 做了什麼

## 變更類型
- [ ] 新功能
- [ ] Bug 修復
- [ ] 重構
- [ ] 文檔更新

## 測試
- [ ] 已新增/更新測試
- [ ] 所有測試通過

## 相關 Issue
Closes #xxx
```

---

## Code Review 準則

### Reviewer 檢查點

- [ ] 程式碼符合 code-style.md
- [ ] 有適當的測試覆蓋
- [ ] 沒有敏感資訊（API keys 等）
- [ ] 效能沒有明顯問題
- [ ] 文檔有更新（如需要）

---

*Last updated: YYYY-MM-DD*
