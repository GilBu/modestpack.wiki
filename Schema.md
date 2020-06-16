Welcome to the modestpack wiki!

# users

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

# games

| **column name**       | **data type** | **details**               |
|-----------------------|---------------|---------------------------|
| `id`                  | integer       | not null, primary key     |
| `title`               | string        | not null, indexed, unique |
| `price`               | integer       | not null                  |
| `description`         | string        | not null                  |
| `sale`                | integer       | not null                  |
| `platform`            | array         | not null                  |
| `operating system`    | string        | not null                  |
| `developer`           | string        | not null                  |
| `publisher`           | string        | not null                  |
| `system requirements` | string        | not null                  |
| `links`               | string        |                           |
| `ratings`             | string        |                           |
| `rating list`         | array         |                           |
| `created_at`          | datetime      | not null                  |
| `updated_at`          | datetime      | not null                  |

# charities

| **column name**       | **data type** | **details**               |
|-----------------------|---------------|---------------------------|
| `id`                  | integer       | not null, primary key     |
| `name`                | string        | not null, indexed, unique |
| `link`                | string        | not null                  |
| `description`         | string        | not null                  |
| `created_at`          | datetime      | not null                  |
| `updated_at`          | datetime      | not null                  |

# user_libraries

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `owner_id`      | integer       | not null, indexed, unique |
| `game_id`       | integer       | not null                  |
| `purchase_date` | datetime      | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

# shopping_carts

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `user_id`       | integer       | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

# shopping_carts_games

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `cart_id`       | integer       | not null                  |
| `game_id`       | integer       | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

# tags

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `name`          | name          | not null                  | 
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

# game_tags

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `tag_id`        | integer       | not null                  | 
| `game_id`       | integer       | not null                  | 
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* foreign keys: tag_id-tags table; game_id-games table