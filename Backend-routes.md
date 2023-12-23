## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints

### `users`

* `GET /api/users/profile` - return user's profile
* `POST /api/users` - sign up new user

### `session`

* `POST /api/session` - log in user
* `DELETE /api/session` - log out user

### `products`

* `GET /api/products` - return all product listings
* `GET /api/products/:id` - return detailed view of individual product listing
* `POST /api/products` - create new product
* `PUT /api/products/:id` - update product
* `DELETE /api/products/:id` - delete product

### `carts`

* `POST /api/cart` - create cart
* `DELETE /api/cart/:id` - delete cart


### `orders` - (also `cart_items`) (?)

* `POST /api/order` - create order by adding cart_item
* `GET /api/order` - return list of cart items in order
* `PATCH /api/orders/:product_id` - update cart items in cart
* `DELETE /api/order/:product_id` - remove item from the cart

### `transaction`

* `POST /api/transaction` - create transaction
* `GET /api/transaction` - get all transactions
* `GET /api/transaction/:id` - get one transaction

### `reviews`

* `POST /api/reviews/` - create new review
* `GET /api/reviews/` - return list of reviews
* `PATCH /api/reviews/:id` - edit existing review
* `DELETE /api/reviews/:id` - delete existing review