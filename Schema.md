# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
  
## `businesses`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `name`               | string    | not null                       |
| `address`            | string    | not null                       |
| `latitude`           | float     | not null                       |
| `longitude`          | float     | not null                       |
| `category_id`        | bigint    | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `category_id` references `categories`
+ index on `category_id`
+ `has_many reviews`
+ `belongs_to category`
  
## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | text      | not null                       |
| `rating`          | integer   | not null                       |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `business_id`     | bigint    | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `business_id` references `businesses`
+ index on `user_id`
+ index on `business_id`
+ `belongs_to user`
+ `belongs_to business`

## `categories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `name`            | string    | not null                       |      
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `has_many businesses`