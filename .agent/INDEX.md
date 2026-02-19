# .agent Documentation Index

> Claude Code 專案文檔索引
>
> **📌 本文件為參考文件** - 僅在需要完整目錄結構時閱讀
>
> **日常任務入口:** [GUIDELINE.md](./GUIDELINE.md) → [QUICK-NAV.md](./QUICK-NAV.md)

---

## Quick Navigation

| 我想要... | 去哪裡 |
|---------|--------|
| 了解系統架構 | [specs/architecture/](./specs/architecture/) |
| 執行某功能的 SOP | [sop/](./sop/) |
| 查詢過去的 Bug 修復 | [bugfix/](./bugfix/) |
| 查看待辦任務 | [tasks/](./tasks/) |

**Claude Code 快速導航:** [QUICK-NAV.md](./QUICK-NAV.md)

---

## Directory Structure

```
.agent/
├── GUIDELINE.md                # AI 行為規則（每次對話必讀）
├── QUICK-NAV.md                # 關鍵詞快速導航
├── INDEX.md                    # 完整目錄索引（本文件）
│
├── specs/                      # 技術規格（唯讀參考）
│   └── architecture/           # 系統架構
│       ├── project-overview.md
│       ├── module-catalog.md
│       ├── api-endpoints.md
│       └── database-schema.md
│
├── sop/                        # 操作型 SOP（執行指南）
│   └── development/            # 開發規範
│       ├── development-guide.md
│       ├── code-style.md
│       └── git-workflow.md
│
├── bugfix/                     # Bug 修復記錄
├── tasks/                      # 待辦任務
├── features/                   # 功能實作記錄
├── test/                       # 測試文檔
└── archive/                    # 歸檔區
```

---

## Document Types

| 目錄 | 用途 | 使用時機 |
|-----|------|---------|
| `specs/` | 邏輯的 Source of Truth | 了解「是什麼」、系統設計 |
| `sop/` | 實作的執行指南 | 了解「怎麼做」、操作步驟 |
| `bugfix/` | 歷史修復記錄 | 除錯前先查、避免重複 |
| `tasks/` | 進行中任務 | 追蹤進度、待辦事項 |
| `features/` | 已完成功能記錄 | 了解功能實作細節 |
| `test/` | 測試文檔 | 測試策略與覆蓋率 |
| `archive/` | 歷史文檔 | 參考舊資料 |

---

## Development Workflow

```
1. Specs (規格定義)     → specs/[domain]/
   ↓
2. Tasks (實作計畫)     → tasks/[feature]/
   ↓
3. Implementation       → 寫程式碼
   ↓
4. Features (實作記錄)  → features/[feature]/
```

---

## Quick Start for Claude Code

1. **導航優先**: 先讀 [QUICK-NAV.md](./QUICK-NAV.md) 找到相關文件
2. **計畫先行**: 對照 `specs/` 了解系統設計
3. **一致性檢查**: 對照 `sop/` 確保符合團隊標準
4. **除錯查詢**: 先查 `bugfix/` 看是否有類似問題

---

*Last updated: YYYY-MM-DD*
