## `users` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `email` | string | not null, unique, indexed |
| `first name` | string | not null |
| `last name` | string | not null |
| `username` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

