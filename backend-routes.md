# backend routes


## HTML

* `GET /` `StaticPagesController#root`



## API endpoints


### `users`

* `GET /api/users/:id` - SHOW logged in as current user, shows their specified page
* `POST /api/users` - CREATE create new user

  - users can log in and create new user


### `sessions`

* `POST /api/session` - CREATE log in user, return user info
* `GET /api/session/` - SHOW *not sure if i should add this here or not// (I have in routes on rails)
* `DELETE /api/session` - DESTROY log out user

  - users can log in for new session or log out to delete current session


### `addresses`

* `GET /api/addresses` - INDEX shows all users addresses in their address book
* `GET /api/addresses` - SHOW shows users main address
* `POST /api/addresses` - CREATE add a new address to their address book
* `PATCH /api/addresses/:id` - UPDATE update the specified address
* `DELETE /api/addresses/:id` - DESTROY delete specific address from address book

  - users can add, edit, and delete addresses
  - all routes except show page as they will never be showing a single address


### `plants`

* `GET /api/plants` - INDEX index page when viewing all plants
* `GET /api/plants/:id` - SHOW show page for specific plant

  - index of all plants and show page


### `planters`

* `GET /api/planters` - INDEX index page when viewing all planters
* `GET /api/planters/:id` - SHOW show page for specific planter

  - index of all planters and show page


### `accessories`

* `GET /api/accessories` - INDEX index page when viewing all accessories
* `GET /api/accessories/:id` - SHOW show page for specific accessory

  - index of all accessories and show page


### `carts`

* `GET /api/carts` - INDEX index for users cart
* `DELETE /api/carts` - DESTROY user can delete whole cart

  - index displaying all items in current users cart and ability to remove full cart and restart


### `cart_items`

* `GET /api/cart_items` - INDEX index, shows all users items in cart
* `POST /api/cart_items` - CREATE add a new item to cart
* `PATCH /api/cart_items/:id` - UPDATE edit item in cart, add or remove quantity
* `DELETE /api/cart_items/:id` - DESTROY delete item in cart

  - users can add, edit, and delete items in cart
  - all routes except show page as they will never be showing a single item in cart_items
  - ^(it will then link back to the products show page)


### `orders`

* `GET /api/orders` - INDEX index page when viewing all past orders
* `GET /api/orders/:id` - SHOW show page for specific order

  - index of all orders of current user and show page


### `blogs`

* `GET /api/blogs` - INDEX index page when viewing all blog posts
* `GET /api/blogs/:id` - SHOW show page for specific blog

  - index of all blog posts and show page for each


### `plant_db`

* `GET /api/blogs` - INDEX index page when viewing all of plant database
* `GET /api/blogs/:id` - SHOW show page for specific plant care

  - index of all plants in database and show page for each


### `contacts`

* `POST /api/contacts` - CREATE create a new contact us inquiry

  - logged in or logged out user can create a new contact request

