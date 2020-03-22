## Root Component
-
* `Root`
  * `SessionContainer`
  * `App`
    * `NavBar`
    * `AskQuestionContainer` (ask question modal)
    * `HomepageContainer` (the main newsfeed and homepage)
    * `QuestionPageContainer` (page for a specific question, access via `/questions/:id`)
 

## Routes

* `/`
  * `App`
    * `HomepageContainer`

* `/login`
  * `SessionContainer`

* `/question/:questionId`
  * `QuestionPageContainer`



