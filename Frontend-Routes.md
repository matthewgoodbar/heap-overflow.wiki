* `/`
  * `splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/questions`
  * `QuestionIndex` - List of all questions
    * `QuestionPreview` - List item, displays title of question, links to question's show page
* `/questions/:question_id`
  * `Question` - Full question show element, display body
    * `Answer` - Full answer show element, display body
* `/users`
  * `UserPreview` - List item, links to user's show page
* `/users/:user_id`
  * `QuestionPreview` - Questions that this user has asked, links to question
  * `AnswerPreview` - Answers that this user has provided, links to associated question