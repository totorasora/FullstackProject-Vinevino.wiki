# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null                  |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many :ratings`
+ `has_one :wishlist`
+ `has_one :cart`
+ `has_many :wines, through: :wishlist`


## `carts`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | bigint    | not null, indexed, foreign key |

+ `belongs_to :user`
+ `has_many :cart_wines`
+ `has_many :wines, through: :cart_wines`
  

## `cart_wines`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `cart_id`     | bigint    | not null, indexed, foreign key |
| `wine_id`     | bigint    | not null, indexed, foreign key |
| `quantity`    | integer   | not null                       |
| `price`       | float     | not null                       |
| `total_price` | float     | not null                       |

+ Joins table between cart and items
+ `belongs_to :cart`
+ `belongs_to :wine`


## `wishlists`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| `user_id`   | bigint    | not null, indexed, foreign key |
| `wine_id`   | bigint    | not null, indexed, foreign key |

+ Joins table between users and wines
+ `belongs_to :user`
+ `belongs_to :wine`

  
## `ratings`
| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `rating`             | integer   | not null                       |
| `body`               | string    |                                |
| `user_id`            | integer   | not null, indexed, foreign key |
| `wine_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `belongs_to :user`
+ `belongs_to :wine`

  
## `wines`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `name`            | string    | not null                       |
| `type`            | string    | not null                       |
| `region`          | string    | not null                       |
| `country`         | string    | not null                       |
| `price`           | float     | not null                       |
| `year`            | integer   | not null                       |
| `description`     | string    | not null                       |
| `image`           | string    | not null                       |
| `winery`          | integer   | not null                       |       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `has_many :ratings`
+ `has_many :cart_wines`
+ `has_many :carts, through: :cart_wines`
+ `has_many :wishlists`
+ `has_many :users, through: :wishlists`
+ `has_many :wine_grapes`
+ `has_many :grapes, through: :wine_grapes`


## `grapes`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `grape_type` | string    | not null              |

+ `has_many :wine_grapes`
+ `has_many :wines, through: :wine_grapes`


## `wine_grapes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| `grape_id`  | integer   | not null, indexed, foreign key |
| `wine_id`   | bigint    | not null, indexed, foreign key |

+ `belongs_to :grape`
+ `belongs_to :wine`



  has_many :reviews, dependent: :destroy
  has_many :favorites, dependent: :destroy
  has_many :carts, dependent: :destroy
  has_many :wishlists, dependent: :destroy
  has_many :follows, foreign_key: :follower_id, dependent: :destroy
  has_many :followers, through: :follows


