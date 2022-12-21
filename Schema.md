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
+ Index on `email, unique: true`
+ Index on `session_token, unique: true`
+ `has_many questions`
+ `has_many answers`
+ `has_many votes`

## `questions`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `author_id`  | bigint    | not null, indexed, foreign key |
| `title`      | string    | not null, indexed, unique      |
| `body`       | text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
+ Index on `author_id`, references `users`
+ Index on `title, unique: true`
+ `has_many answers`
+ `belongs_to author`

## `answers`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `author_id`   | bigint    | not null, indexed, foreign key |
| `question_id` | bigint    | not null, indexed, foreign key |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
+ Index on `author_id`, references `users`
+ Index on `question_id`, references `questions`
+ `has_many votes`
+ `belongs_to author`
+ `belongs_to question`

## `votes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `voter_id`   | bigint    | not null, indexed, foreign key |
| `answer_id`  | bigint    | not null, indexed, foreign key |
| `vote_type`  | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
+ Index on `voter_id`, references `users`
+ Index on `answer_id`, references `answers`
+ `belongs_to voter`
+ `belongs_to answer`
+ Unique on pair `[voter_id, answer_id]`