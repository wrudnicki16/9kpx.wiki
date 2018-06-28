# Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | indexed, unique           |
| `email`           | string    | indexed, unique           |
| `img_url`         | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `photos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | text      | not null                       |
| `poster_id`          | integer   | not null, indexed, foreign key |
| `url`                | string    | not null, unique               |
| `date_taken`         | date      | none                           |
| `category`           | string    | not null                       |
| `created_at`         | datetime  | not null, indexed              |
| `updated_at`         | datetime  | not null                       |

 ## `follows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `followee_id`        | integer   | not null, indexed, foreign key |
| `follower_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

 ## `likes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `liker_id`           | integer   | not null, indexed, foreign key |
| `liked_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |