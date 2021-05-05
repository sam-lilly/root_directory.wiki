## `users` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `email` | string | not null, unique, indexed |
| `first_name` | string | not null |
| `last_name` | string | not null |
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
`user` has many `blogs`
<br>
`user` has many `comments`
<br>
<br>
<br>


## `addresses` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `user_id` | string | foreign key, not null, indexed |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `company` | string | |
| `street_number` | integer | not null |
| `street_address_line_1` | string | not null |
| `street_address_line_2` | string | |
| `city` | string | not null |
| `state` | string | not null |
| `zip_code` | string | not null, length: 5 |
| `phone_number` | string | not null, length: 10 |
| `country` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`address` belongs to `user`
<br>
<br>
<br>


## `products` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `category` | string | not null |
| `price` | float | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`category` within:
-plants
-planters
-accessories
<br>
<br>
<br>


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
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`plant` belongs to `product`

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
<br>
<br>
<br>


## `planters` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `product_id` | integer | foreign key, not null |
| `name` | string | not null |
| `size` | string | not null |
| `color` | string | not null |
| `material` | string | not null |
| `overview` | text | not null |
| `details` | text | not null |
| `dimensions` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`planter` belongs to `product`
<br>
<br>
<br>


## `accessories` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `product_id` | integer | foreign key, not null |
| `name` | string | not null |
| `overview` | text | not null |
| `details` | text | not null |
| `dimensions` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`accessory` belongs to `product`
<br>
<br>
<br>


## `cart` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `user_id` | integer | foreign key, not null, indexed |
| `completed` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`cart` belongs to `user`
<br>
`cart` has many `cart_items`
<br>
<br>
<br>


## `cart_items` joins table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `cart_id` | integer | foreign key, not null, indexed |
| `product_id` | integer | foreign key, not null, indexed |
| `quantity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`cart_items` belong to `cart`
<br>
`cart_items` belong to `product`
<br>
<br>
<br>


## `orders` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `user_id` | integer | foreign key, not null, indexed |
| `cart_id` | integer | foreign key, not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`order` belongs to `user`
<br>
`order` belongs to `cart`
<br>
<br>
<br>


## `blog` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `user_id` | string | foreign key, not null |
| `title` | string | not null, indexed |
| `body` | text | not null |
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

`comment` belongs to `blog`
<br>
`comment` belongs to `user`
<br>
<br>
<br>


## `contacts` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `name/company` | string | not null |
| `email` | string | foreign key, not null |
| `phone_number` | string | not null, length: 10 |
| `reference` | string | not null |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`reference:` within
-yelp
-google
-instagram
-pinterest
<br>
<br>
<br>
