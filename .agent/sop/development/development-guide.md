# Development Guide

> 開發流程指南

---

## 環境設置

### 前置需求

- Node.js >= 18 <!-- TODO: 調整版本 -->
- npm / yarn / pnpm
- <!-- TODO: 其他需求 -->

### 安裝步驟

```bash
# 1. Clone 專案
git clone <repo-url>
cd <project-name>

# 2. 安裝依賴
npm install

# 3. 設定環境變數
cp .env.example .env
# 編輯 .env 填入必要設定

# 4. 啟動開發伺服器
npm run dev
```

---

## 開發流程

### 新功能開發

```
1. 從 main 建立 feature branch
   git checkout -b feature/功能名稱

2. 閱讀相關 specs/
   了解業務邏輯和資料模型

3. 實作功能
   遵循 code-style.md 規範

4. 撰寫測試
   確保測試覆蓋

5. 提交 PR
   遵循 git-workflow.md 規範

6. 更新文檔
   如有需要，更新 specs/ 或 sop/
```

### Bug 修復

```
1. 查閱 bugfix/ 是否有相似問題

2. 建立 bugfix branch
   git checkout -b bugfix/問題描述

3. 重現問題
   先寫失敗的測試

4. 修復問題

5. 驗證修復
   確保測試通過

6. 記錄到 bugfix/
   重要 bug 需記錄
```

---

## 常用指令

```bash
# 開發
npm run dev           # 啟動開發伺服器
npm run build         # 建置專案

# 測試
npm run test          # 執行所有測試
npm run test:unit     # 單元測試
npm run test:e2e      # 端對端測試

# 其他
npm run lint          # 程式碼檢查
npm run format        # 格式化程式碼
```

---

## 疑難排解

### 常見問題 1

**問題**: <!-- 描述 -->
**解法**: <!-- 解法 -->

### 常見問題 2

**問題**: <!-- 描述 -->
**解法**: <!-- 解法 -->

---

*Last updated: YYYY-MM-DD*
