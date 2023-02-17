# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null                  |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
+ `has_many wishlist_wines`
  
## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `rating`             | integer   | not null, primary key          |
| `body  `             | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
  
## `wines`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `name`            | string    | not null, indexed, unique      |
| `type`            | string    | not null                       |
| `region`          | string    | not null                       |
| `pair_food`       | string    | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[:wine_id, :wishlist_id], unique: true`
+ `belongs_to wishlist`
