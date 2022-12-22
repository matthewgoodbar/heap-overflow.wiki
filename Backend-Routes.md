## HTML
+ `GET /` - `StaticPagesController#root`

## API Endpoints
### `questions`
+ `GET /api/questions` - Returns relevant questions, filtered by search terms
+ `GET /api/questions/:question_id` - Returns single question
+ `POST /api/questions` - Write question to db
+ `PATCH /api/questions/:question_id` - Edit question
+ `DELETE /api/questions/:question_id` - Delete question
### `answers`
+ `POST /api/answers` - Write answer to db
+ `PATCH /api/answers/:answer_id` - Edit answer
+ `DELETE /api/answers/:answer_id` - Delete answer
### `users`
+ `GET /api/users` - Returns all users
+ `GET /api/users/:user_id` - Returns single user
+ `POST /api/users` - Write user to db
+ `PATCH /api/users/:user_id` - Edit user
+ `DELETE /api/users/:user_id` - Delete user
### `session`
+ `GET /api/session` - Returns current user session info
+ `POST /api/session` - Login user
+ `DELETE /api/session` - Logout user
