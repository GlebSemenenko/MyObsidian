DATA DEFENITION LANGUAGE

1) CREATE - создание сущности
- Можно создать [[View]], таблицу, временную таблицу, [[Schema]]

```sql
CREATE TABLE IF NOT EXISTS sat_users (
user_id UUID NOT NULL,
user_key VARCHAR(36) NOT NULL,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
PRIMARY KEY (user_id, user_key)
);
```