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

`user` has many `addresses`
<br>
`user` has one `cart`
<br>
`user` has many `orders`
<br>
`user` has many `comments`


## `address` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `user_id` | string | foreign key, not null, indexed |
| `first name` | string | not null |
| `last name` | string | not null |
| `street_number` | integer | not null |
| `street_address_line_1` | string | not null |
| `street_address_line_2` | string | |
| `zip_code` | integer | not null, length:5 |
| `country` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`address` belongs to `user`


## `products` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `category` | string | not null |
| `price` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`category` within:
-plants
-planters
-accessories


## `plants` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `product_id` | integer | foreign key, not null |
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

`plants` belong to `product`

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
| `product_id` | integer | foreign key, not null |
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

`planters` belong to `product`


## `cart` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `user_id` | integer | foreign key, not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`cart` belongs to `user`


## `cart_items` joins table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `cart_id` | integer | foreign key, not null, indexed |
| `product_id` | integer | foreign key, not null, indexed |
| `quantity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `orders` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `user_id` | integer | foreign key, not null, indexed |
| `cart_id` | integer | foreign key, not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`orders` belongs to `user`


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


## `blog` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `user_id` | string | |
| `type` | string | |
| `` | string | |
| | | |
| | | |
| | | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`blog` belongs to `user`
<br>
`blog` has many `comments`
<br>
<br>
<br>

## `comments` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `blog_id` | string | foreign key, not null |
| `user_id` | string | foreign key, not null |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`comments` belong to `blog`
<br>
`comments` belong to `user`

