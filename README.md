# Agent Docs Template

> Agentic Documentation System - AI 協作知識管理模板

---

## 這是什麼？

這是一套專為 AI 協作開發設計的文檔系統模板（又稱 **Context Engineering** 或 **Agentic Documentation**）。

讓 Claude Code / Cursor 等 AI 工具能夠：
- 快速理解專案結構
- 遵循團隊標準
- 累積知識（避免重複踩坑）

---

## 快速開始

### 方式 1：Use this template（推薦）

1. 點擊 GitHub 上的 **"Use this template"** 按鈕
2. 建立新的 repository
3. 開始使用

### 方式 2：手動複製

```bash
git clone https://github.com/YOUR_USERNAME/agent-docs-template.git my-project
cd my-project
rm -rf .git
git init
```

---

## 使用方式

### 1. 更新 CLAUDE.md

編輯根目錄的 `CLAUDE.md`，填入專案資訊：
- 專案名稱
- 技術棧
- 命名規範

### 2. 填寫架構文件

編輯 `.agent/specs/architecture/` 下的文件：
- `project-overview.md` - 專案概述
- `module-catalog.md` - 模組清單
- `api-endpoints.md` - API 端點
- `database-schema.md` - 資料庫結構

### 3. 擴充 QUICK-NAV.md

根據專案領域，在 `.agent/QUICK-NAV.md` 新增關鍵詞索引。

### 4. 持續更新

開發過程中：
- 新功能 → 更新 `specs/` 和 `sop/`
- 修 Bug → 記錄到 `bugfix/`
- 完成功能 → 記錄到 `features/`

---

## 目錄結構

```
.
├── CLAUDE.md                    # AI 讀取的專案規則
├── README.md                    # 本文件
│
└── .agent/                      # 文檔系統
    ├── GUIDELINE.md             # AI 行為規則（入口）
    ├── QUICK-NAV.md             # 關鍵詞索引
    ├── INDEX.md                 # 完整目錄
    │
    ├── specs/                   # 「是什麼」- 規格
    │   └── architecture/        # 系統架構
    │
    ├── sop/                     # 「怎麼做」- 流程
    │   └── development/         # 開發規範
    │
    ├── bugfix/                  # Bug 修復記錄
    ├── tasks/                   # 進行中任務
    ├── features/                # 已完成功能
    ├── test/                    # 測試文檔
    └── archive/                 # 歸檔區
```

---

## 核心概念

### 文件角色分工

| 目錄 | 回答問題 | 讀取時機 |
|-----|---------|---------|
| `specs/` | 是什麼？ | 理解業務邏輯 |
| `sop/` | 怎麼做？ | 實作時參考 |
| `bugfix/` | 踩過什麼坑？ | 除錯前先查 |

### Context 預算分配

AI 的上下文有限，所以設計了分層讀取：

```
🔴 必讀區（30%）：GUIDELINE + 相關 specs
🟡 按需區（20%）：相關 sop 或 bugfix
🟢 保留區（50%）：程式碼閱讀和實作
```

---

## 自訂擴充

### 新增業務領域

1. 建立 `specs/your-domain/` 目錄
2. 建立 `sop/your-domain/` 目錄
3. 在 `QUICK-NAV.md` 新增關鍵詞

### 新增文件類型

可以根據需求新增：
- `requirements/` - 需求文檔
- `design/` - 設計決策
- `api-docs/` - API 文檔

---

## License

MIT

---

## 貢獻

歡迎提交 Issue 和 PR！
