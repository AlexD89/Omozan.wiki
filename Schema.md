# Schema

## `Users`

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

## `Products`

**Column name**  | **Data type** | **Details**
-----------------|---------------|------------
`id`             | integer       | not null, primary key
`name`           | string        | not null, indexed
`description`    | text          | not null
`price`          | integer       | not null
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

* index on `name`

## `Carts`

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

## `Reviews`

**Column name**  | **Data type** | **Details**
-----------------|---------------|------------
`id`             | integer       | not null, primary key
`title`          | string        | not null
`body`           | text          | not null
`score`          | integer       | not null
`author_id`      | integer       | not null, indexed, foreign key
`product_id`     | integer       | not null, indexed, foreign key
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

* index on `user_id`
* index on `product_id`
* `author_id` references `users`
* `product_id` references `products`
 