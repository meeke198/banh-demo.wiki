# Postgres Database Schema

## `users`

| Column name       | Data type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `phone`           | date      | not null                  |
| `address`         | date      | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true
* association: has_one cart
* association: has_many reviews
* association: has_many orders
* association: has_many transactions

##  `products`
| Column name           | Data type | Details                             |
|-----------------------|-----------|-------------------------------------|
| `id`                  | integer   | not null, primary key               |
| `product_name`        | string    | not null                            |
| `category_id`         | integer   |                                     |
| `quantity`            | integer   | not null                            |         
| `description`         | text      | not null, limit 300                 |
| `price`               | integer   | not null                            |
| `discount`            | float     |                                     |
| `description`         | text      | not null, limit 300                 |
| `photo`               | ?         |     ?                               |
| `created_at`          | datetime  | not null                            |
| `updated_at`          | datetime  | not null                            |
* association: has_many reviews

##  `categories`
| Column name           | Data type | Details                             |
|-----------------------|-----------|-------------------------------------|
| `id`                  | integer   | not null, primary key               |
| `name`                | string    | not null                            |        
| `description`         | text      | not null, limit 300                 |
| `created_at`          | datetime  | not null                            |
| `updated_at`          | datetime  | not null                            |
* association: has_many products

## `carts`
| Column name | Data type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
| `cart_items_id`| integer| not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

* index on: user_id, unique: true
* `user_id` references `users`
* association: has_many cart_items/orders
* association: belongs_to one user

## `cart_items`

| Column name | Data type| Details                                |
|-------------|----------|----------------------------------------|
| `id`        | integer  | not null, primary key                  |
| `cart_id`   | integer  | not null, unique, indexed, foreign key |
| `product_id`| integer  | not null, unique, indexed, foreign key |
| `quantity`  | integer  | not null                               |
| `price`     | integer  | not null                               |
| `discount`  | integer  | not null                               |
| `subtotal`  | integer  | not null                               |
| `tax`       | integer  | not null                               |
| `promo_code`| string   |                                        |
| `total`     | integer  | not null                               |
| `status`    | string   | not null                               |
| `created_at`| datetime | not null                               |
| `updated_at`| datetime | not null                               |

* index on: cart_id, unique: true
* index on: product_id, unique: true
* `cart_id` references `carts`
* `product_id` references `products`
* association: has_many products
* association: belong_to cart


## `orders`

| Column name | Data type| Details                                |
|-------------|----------|----------------------------------------|
| `id`        | integer  | not null, primary key                  |
| `cart_items_id`| integer| not null, unique, indexed, foreign key|
| `shipping_ad`| string  | not null                               |
| `billing_ad`| string   | not null                               |
| `phone`     | string   | not null                               |
| `status`    | string   | not null                               |
| `created_at`| datetime | not null                               |
| `updated_at`| datetime | not null                               |

* index on: cart_items_id, unique: true
* index on: product_id, unique: true
* `cart_id` references `carts`
* `product_id` references `products`
* association: has_many products
* association: has_one cart

## `invoices`

| Column name | Data type| Details                                |
|-------------|----------|----------------------------------------|
| `id`        | integer  | not null, primary key                  |
| `user_id`   | integer  | not null, unique, indexed, foreign key |
| `order_id`  |integer  | not null, unique, indexed, foreign key  |
| `cart_items_id`|integer| not null, unique, indexed, foreign key  |
| `created_at`| datetime | not null                               |
| `updated_at`| datetime | not null                               |

* index on: cart_items_id, unique: true
* index on: order_id, unique: true
* `user_id` references `users`
* `order_id` references `orders`
* `cart_items_id` references `cart_items`
* association: belongs_to user
* association: belongs_to order
* association: belongs_to cart_items

## `transactions`

| Column name   | Data type | Details                                |
|---------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `user_id`     | integer   | not null, unique, indexed, foreign key |
| `order_id`    | integer   | not null, unique, indexed, foreign key |
| `code`        | text      | not null-payment id provide by payment gateway                              
| `type`        | text      | not null-type of order transaction:Credit or Debit.                            
| `status`      | string    | not null-New, Cancelled, Pending, Rejected,Success.                          
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

* index on: order_id, unique: true
* `user_id` references `users`
* `order_id` references `orders`
* association: belongs_to users
* association: belong_to orders

## `reviews`

| Column name   | Data type | Details                                |
|---------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `reviewer_id` | integer   | not null, unique, indexed, foreign key |
| `product_id`  | integer   | not null, unique, indexed, foreign key |
| `title`       | text      | not null                               |
| `content`     | text      | not null                               |
| `rating`      | integer   | not null                               |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

* index on: product_id, unique: true
* index on: reviewer_id, unique: true
* `product_id` references `products`
* `reviewer_id` references `users`
* association: belongs_to reviewer
* association: belongs_to product