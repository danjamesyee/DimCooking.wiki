## `users`

| column name   | data type     | details  |
| ------------- |:-------------:| :-----   |
| `id`          | integer     | not null, primary key     |
| `username`    | string      | not null, indexed, unique |
| `email`       | string      | not null, indexed, unique |
| `password_digest` | string  | not null                  |
| `session_token` | string    | not null, indexed, unique |
| `created_at`  | datetime    | not null.                 |
| `updated_at`  | datetime    | not null.                 |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `recipes`

| column name   | data type     | details  |
| ------------- |:-------------:| :-----   |
| `id`          | integer     | not null, primary key     |
| `summary`     | string      | not null                  |
| `ingredients`       | string| not null                  |
| `preparation` | string      | not null                  |
| `author_id`   | integer     | not null, indexed, foreign key |
| `created_at`  | datetime    | not null.                 |
| `updated_at`  | datetime    | not null.                 |

* `author_id` references `users`
* index on `author_id`

## `cooking notes`
| column name   | data type     | details  |
| ------------- |:-------------:| :-----   |
| `id`          | integer     | not null, primary key     |
| `body`        | string      | not null                  |
| `author_id`   | integer     | not null, indexed, foreign key |
| `recipe_id`   | integer     | not null, indexed, foreign key |
| `created_at`  | datetime    | not null                 |
| `updated_at`  | datetime    | not null                 |

* `author_id` references `users`
* `recipe_id` references `recipes`
* index on `[:recipe_id, :author_id], unique: true`