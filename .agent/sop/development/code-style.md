# Code Style Guide

> 程式碼風格規範

---

## 命名規範

### 檔案命名

| 類型 | 規範 | 範例 |
|-----|------|-----|
| 一般檔案 | kebab-case | `user-service.ts` |
| 元件 | PascalCase | `UserProfile.tsx` |
| 測試 | 原檔名 + .spec | `user-service.spec.ts` |

### 變數命名

| 類型 | 規範 | 範例 |
|-----|------|-----|
| 變數 | camelCase | `userName` |
| 常數 | UPPER_SNAKE | `MAX_RETRY_COUNT` |
| 類別 | PascalCase | `UserService` |
| 介面 | PascalCase | `UserProfile` |

---

## 程式碼結構

### 檔案結構

```typescript
// 1. Imports (依序)
import { external } from 'external-lib'    // 外部套件
import { internal } from '@/internal'       // 內部模組
import { local } from './local'             // 本地檔案

// 2. Types/Interfaces
interface Props {
  // ...
}

// 3. Constants
const DEFAULT_VALUE = 10

// 4. Main Export
export function mainFunction() {
  // ...
}

// 5. Helper Functions (private)
function helperFunction() {
  // ...
}
```

---

## TypeScript 規範

### 型別定義

```typescript
// ✅ 好：明確定義型別
function getUser(id: string): Promise<User> {
  // ...
}

// ❌ 避免：隱式 any
function getUser(id) {
  // ...
}
```

### 錯誤處理

```typescript
// ✅ 好：使用 try-catch 並處理特定錯誤
try {
  await riskyOperation()
} catch (error) {
  if (error instanceof SpecificError) {
    // 處理特定錯誤
  }
  throw error
}
```

---

## 註解規範

```typescript
/**
 * 函式說明（什麼時候需要寫）
 * - 複雜的業務邏輯
 * - 非直觀的實作
 * - Public API
 */
function complexFunction(param: string): Result {
  // 行內註解：解釋「為什麼」而非「什麼」
  // 因為舊系統限制，需要特殊處理
  const processed = specialHandle(param)
  return processed
}
```

---

## 工具設定

### ESLint

參考 `.eslintrc.js`

### Prettier

參考 `.prettierrc`

---

*Last updated: YYYY-MM-DD*
