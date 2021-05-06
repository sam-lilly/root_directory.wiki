# backend routes


## HTML

* `GET /` `StaticPagesController#root`



## API endpoints


### `users`

* `GET /api/users/:id` - logged in as current user, shows their specified page
* `POST /api/users` - create new user

  - users can log in and create new user


### `sessions`

* `POST /api/session` - log in user, return user info
* `DELETE /api/session` - log out user

  - users can log in for new session or log out to delete current session


### `addresses`

* `GET /api/addresses` - shows all users addresses in their address book
* `GET /api/addresses/new` - form to add a new address
* `POST /api/addresses` - add a new address to their address book
* `GET /api/addresses/:id/edit` - form to edit existing address
* `PATCH /api/addresses/:id` - update the specified address
* `DELETE /api/addresses/:id` - delete specific address from address book

  - users can add, edit, and delete addresses
  - all routes except show page as they will never be showing a single address


### `products`

* `GET /api/products` - show a list of all products in specified category
* `GET /api/products/:id` - show page for specific product

^not sure if need products page since there isn't an index page for all products


### `plants`

* `GET /api/plants` - index page when viewing all plants
* `GET /api/plants/:id` - show page for specific plant

  - index of all plants and show page


### `planters`

* `GET /api/planters` - index page when viewing all planters
* `GET /api/planters/:id` - show page for specific planter

  - index of all planters and show page


### `accessories`

* `GET /api/accessories` - index page when viewing all accessories
* `GET /api/accessories/:id` - show page for specific accessory

  - index of all accessories and show page


### `carts`

* `GET /api/carts` -index for users cart
* `DELETE /api/carts` -user can delete whole cart

  - index displaying all items in current users cart and ability to remove full cart and restart
<br>
^would I need index page in carts if I have an index page for cart items ?


### `cart_items`

* `GET /api/cart_items` - index, shows all users items in cart
* `POST /api/cart_items` - add a new item to cart
* `PATCH /api/cart_items/:id` - edit item in cart, add or remove quantity
* `DELETE /api/cart_items/:id` - delete item in cart

  - users can add, edit, and delete items in cart
  - all routes except show page as they will never be showing a single address


### `orders`

* `GET /api/orders` - index page when viewing all past orders
* `GET /api/orders/:id` - show page for specific order

  - index of all orders of current user and show page


### `blogs`

* `GET /api/blogs` - index page when viewing all blog posts
* `GET /api/blogs/:id` - show page for specific blog

  - index of all blog posts and show page for each


### `plant_db`

* `GET /api/blogs` - index page when viewing all of plant database
* `GET /api/blogs/:id` - show page for specific plant care

  - index of all plants in database and show page for each


### `contacts`

* `POST /api/contacts` - create a new contact us inquiry

  - logged in or logged out user can create a new contact request

