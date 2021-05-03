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


## `plants` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `name` | string | not null, indexed |
| `type` | string | not null, indexed |
| `size` | string | not null, indexed |
| `light` | string | not null, indexed |
| `care_level` | string | not null, indexed |
| `benefits` | string | not null, indexed |
| `overview` | text | not null |
| `care` | text | not null |
| `price` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`size:` within
-small
-medium
-large
-hanging

`light:` within
-low_light
-medium_light
-high_light

`care_level:` within
-beginners
-experienced
-adept

`benefits:` within
-air_purifying
-easy_plants
-pet_friendly
-drought_tolerant


## `planters` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `name` | string | not null |
| `size` | string | not null |
| `type` | string | not null |
| `color` | string | not null |
| `material` | string | not null |
| `overview` | text | not null |
| `details` | text | not null |
| `dimensions` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `name` | string | |
| `type` | string | |
| `` | string | |
| | | |
| | | |
| | | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


