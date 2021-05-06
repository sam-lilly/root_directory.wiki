# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - logged in as current user, shows their specified page
* `POST /api/users` - create new user


### `sessions`

* `POST /api/session` - log in user, return user info
* `DELETE /api/session` - log out user


### `addresses`

* `GET /api/addresses` - shows all users addresses in their address book
* `GET /api/addresses/new` - form to add a new address
* `POST /api/addresses` - add a new address to their address book
* `GET /api/addresses/:id/edit - form to edit existing address
* `PUT /api/addresses/:id` - update the specified address
* `DELETE /api/addresses/:id` - delete specific address from address book


### `products`

* `GET /api/products` - show a list of all products in specified category
* `GET /api/products/:id` - show page for specific product

^not sure if need products page since there isn't an index page for all products


### `plants`

* `GET /api/plants` - index page when viewing all plants
* `GET /api/plants/:id` - show page for specific plant


### `planters`

* `GET /api/planters` - index page when viewing all planters
* `GET /api/planters/:id` - show page for specific planter


### `accessories`

* `GET /api/accessories` - index page when viewing all accessories
* `GET /api/accessories/:id` - show page for specific accessory


### `carts`

### `cart_items`

### `orders`

### `blogs`

### `plant_db`

### `contacts`

