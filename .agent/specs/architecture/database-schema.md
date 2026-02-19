# Database Schema

> 資料庫結構說明

---

## 資料表總覽

| 資料表 | 說明 |
|-------|------|
| `users` | 使用者資料 |
| <!-- TODO --> | |

---

## Schema 詳情

### users

| 欄位 | 型別 | 說明 |
|-----|------|-----|
| id | UUID | 主鍵 |
| email | VARCHAR(255) | 電子郵件 |
| created_at | TIMESTAMP | 建立時間 |
| updated_at | TIMESTAMP | 更新時間 |

**索引**:
- `idx_users_email` (email)

**關聯**:
- 無

---

## ER Diagram

```
┌─────────────┐       ┌─────────────┐
│    users    │       │   orders    │
├─────────────┤       ├─────────────┤
│ id (PK)     │──────▶│ user_id(FK) │
│ email       │       │ id (PK)     │
│ ...         │       │ ...         │
└─────────────┘       └─────────────┘
```

<!-- TODO: 根據實際資料庫結構繪製 -->

---

## Migration 紀錄

| 版本 | 日期 | 變更 |
|-----|------|-----|
| 001 | YYYY-MM-DD | 初始 schema |

---

*Last updated: YYYY-MM-DD*
