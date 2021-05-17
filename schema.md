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
| `address_1` | string | not null |
| `address_2` | string | |
| `city` | string | not null |
| `state` | string | not null |
| `country` | string | not null |
| `zip_code` | string | not null, length: 5 |
| `phone_number` | string | not null, length: 10 |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`address` belongs to `user`
<br>
`address` has many `orders` **cannot look up orders by address/ not putting this on the model, (don't think it's necessary)
<br>
<br>
<br>


## `products` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `category` | string | not null |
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
| `product_id` | integer | foreign key, not null, indexed |
| `plant_db_id` | integer | foreign key, not null, indexed |
| `name` | string | not null, indexed |
| `inches` | integer | not null, indexed |
| `price` | float | not null, indexed |
| `plant_type` | string | not null, indexed |
| `size` | string | not null, indexed |
| `light` | string | not null, indexed |
| `care_level` | string | not null, indexed |
| `benefits` | string | not null, indexed |
| `overview` | text | not null |
| `care` | text | not null |
| `height` | string | not null |
| `lighting` | string | not null |
| `lightreq` | string | not null |
| `water` | string | not null |
| `humidity` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`plant` belongs to `product`<br>
`plant` belongs to `plant_db`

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
*can have more than one of these, need to see how to implement

<br>
<br>
<br>


## `planters` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `product_id` | integer | foreign key, not null, indexed |
| `name` | string | not null, indexed |
| `planter_type` | string | |
| `price` | float | not null, indexed |
|`inches` | integer | not null, need to add index to this later |
| `size` | string | not null, indexed |
| `color` | string | not null, indexed |
| `material` | string | not null, indexed |
| `overview` | text | not null |
| `details` | text | not null |
| `dimensions` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`planter` belongs to `product`

`colors:` within
-white
-pale salmon
-stone
-terracotta
-black

`materials:` within
-ceramic
-fiberstone
-recyclable plastic

`type:` to include
-self watering
-desktop
-standing
*can have more than one of these

<br>
<br>
<br>


## `accessories` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `product_id` | integer | foreign key, not null, indexed |
| `name` | string | not null, indexed |
| `price` | float | not null, indexed |
| `overview` | text | not null |
| `details` | text | not null |
| `dimensions` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`accessory` belongs to `product`
<br>
<br>
<br>


## `carts` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `user_id` | integer | foreign key, not null, indexed |
| `completed` | boolean | not null, indexed |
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
| `address_id` | integer | foreign_key, not null, indexed |
| `delivery_date` | datetime | not null |
| `delivery_type` | string | not null |
| `order_total` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`delivery_type:` within
-pickup
-delivery
-shipping

`order` belongs to `user`
<br>
`order` belongs to `cart`
<br>
`order` belongs to `address`
<br>
<br>


## `blogs` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `title` | string | not null, indexed |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


<br>
<br>
<br>


## `plant_dbs` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `plant_id` | integer | foreign key, not null, indexed |
| `name` | string | not null, indexed |
| `placement` | text | |
| `routine_maintenance` | text | |
| `recommended_pots` | text | |
| `recommended_accessories` | text | |
| `faq` | text | |
| `standard_planter_instructions` | text | |
| `self_watering_container_instructions` | text | |
| `additional_care_guides` | text | |

`plant_dbs` has many `plants`
<br>
<br>
<br>

## `contacts` table

| column name | data type | details |
|---|---|---|
| `id` | integer | primary key, not null |
| `name/company` | string | not null |
| `email` | string | not null, indexed |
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
