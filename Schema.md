# Schema

## `users`

**Column name**  | **Data type** | **Details**
-----------------|---------------|------------
`id`             | integer       | not null, primary key
`name`           | string        | not null
`email`          | string        | not null, indexed, unique
`session_token`  | string        | not null, indexed, unique
`password_digest`| string        | not null
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

* index on `email, unique: true`
* index on `session_token, unique: true`

## `products`

**Column name**  | **Data type** | **Details**
-----------------|---------------|------------
`id`             | integer       | not null, primary key
`title`          | string        | not null, indexed
`description`    | text          | not null
`price`          | float         | not null
`category_id`    | integer       | not null, indexed
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

* index on `name`
* index on `category_id`

## `categories`

**Column name**  | **Data type** | **Details**
-----------------|---------------|------------
`id`             | integer       | not null, primary key
`title`          | string        | not null
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

## `carts`

**Column name**  | **Data type** | **Details**
-----------------|---------------|------------
`id`             | integer       | not null, primary key
`product_qty`    | integer       | not null
`buyer_id`       | integer       | not null, indexed, foreign key
`product_id`     | integer       | not null, indexed, foreign key
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

* index on `user_id`
* index on `product_id`
* `buyer_id` references `users`
* `product_id` references `products`

## `reviews`

**Column name**  | **Data type** | **Details**
-----------------|---------------|------------
`id`             | integer       | not null, primary key
`title`          | string        | not null
`body`           | text          | not null
`score`          | float         | not null
`author_id`      | integer       | not null, indexed, foreign key
`product_id`     | integer       | not null, indexed, foreign key
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

* index on `author_id`
* index on `product_id`
* `author_id` references `users`
* `product_id` references `products`
 