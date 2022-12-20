* `/`
  * `splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/questions`
  * `NewQuestionButton` - Links to new question form
  * `QuestionIndex` - List of all questions
    * `QuestionPreview` - List item, displays title of question, links to question's show page
* `/questions/:question_id`
  * `Question` - Full question show element, display body
    * `Answer` - Full answer show element, display body
      * `UpvoteButton` - Adds upvote to answer, only available if logged in
      * `DownvoteButton` - Adds downvote to answer, only available if logged in
  * `EditQuestionButton` - Links to question's edit form, only available to author
  * `DeleteQuestionButton` - Deletes question, only available to author
  * 'EditAnswerButton` - Links to answer's edit form, only available to author
  * `DeleteAnswerButton` - Deletes answer, only available to author
* `/users`
  * `UserPreview` - List item, links to user's show page
* `/users/:user_id`
  * `QuestionPreview` - Questions that this user has asked, links to question
  * `AnswerPreview` - Answers that this user has provided, links to associated question