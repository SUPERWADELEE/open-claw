# Claude Code Project Rules

> [專案名稱] - [技術棧簡述]
>
> <!-- TODO: 更新專案資訊 -->

---

## Core Workflow

1. **Guideline First**: 任何分析前，先讀 `.agent/GUIDELINE.md` 判斷任務類型
2. **Navigate**: 用 `.agent/QUICK-NAV.md` 關鍵詞定位相關文件
3. **Read**: 依任務類型讀取 specs → sop
4. **Consistency Check**: 對照 `.agent/sop/` 確保符合團隊標準

---

## File Usage

| 目錄 | 用途 | 使用時機 |
|-----|------|---------|
| `specs/` | Source of Truth | 了解「是什麼」 |
| `sop/` | 執行指南 | 了解「怎麼做」 |
| `bugfix/` | Bug 修復記錄 | 除錯前先查 |
| `tasks/` | 進行中任務 | 追蹤進度 |
| `features/` | 完成記錄 | 參考實作細節 |

---

## Key Directories

```
.agent/
├── GUIDELINE.md       # 入口 - 任務判斷 & 讀取順序
├── QUICK-NAV.md       # 關鍵詞索引
├── specs/             # 技術規格
├── sop/               # 操作流程
├── bugfix/            # Bug 記錄
├── tasks/             # 任務追蹤
├── features/          # 功能記錄
└── test/              # 測試文檔
```

---

## Post-Implementation

完成任務後，詢問：
> "Should I update any SOPs or Specs to reflect these changes?"

---

## Consistency Rules

### 命名規範

<!-- TODO: 根據專案調整 -->

- 檔案名稱：kebab-case
- 類別名稱：PascalCase
- 變數名稱：camelCase

### API 路由

<!-- TODO: 根據專案調整 -->

- 使用 kebab-case
- RESTful 風格

### 測試

- 單元測試：`*.spec.ts`
- 整合測試：`*.e2e.spec.ts`

---

## Technology Stack

<!-- TODO: 填入專案技術棧 -->

- **Backend**:
- **Database**:
- **其他**:

---

## Quick Commands

```bash
# 開發
npm run dev

# 測試
npm run test

# 建置
npm run build
```

---

*For workflow guide, see `.agent/GUIDELINE.md`*
