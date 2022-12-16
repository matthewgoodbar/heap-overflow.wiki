# Schema
## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | String    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ Index on `username, unique: true`

## `questions`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `author_id`  | bigint    | not null, indexed, foreign key |
| `title`      | string    | not null, indexed, unique      |
| `body`       | text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

## `answers`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `author_id`   | bigint    | not null, indexed, foreign key |
| `question_id` | bigint    | not null, indexed, foreign key |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `votes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `voter_id`   | bigint    | not null, indexed, foreign key |
| `answer_id`  | bigint    | not null, indexed, foreign key |
| `vote_type`  | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |