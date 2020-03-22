## HTML

• `GET`: `/StaticPagesController#root`

## API Endpoints

### `session`

• `POST`: `/api/session`

• `DELETE`: `/api/session`

### `users`

• `GET`: `/api/users` - Find users

• `POST`: `/api/users` - Sign up users

• `GET`: `/api/users/:id` - Find specific user

• `GET`: `/api/questions/:question_id/users` - Get all users that answered a question

• `GET`: `/api/answers/:answer_id/users` - Get all users that responded to an answer


### `questions`

• `GET`: `/api/questions` - Get all questions

• `GET`: `/api/questions/:id` - Get particular question

• `POST`: `/api/questions` - Post a question

• `DELETE`: `/api/questions/:id` - Delete a particular question

• `PATCH`: `/api/questions/:id` - Edit a particular question

### `answers`

• `GET`: `/api/answers` - Get all answers

• `POST`: `/api/answers` - Post an answer

• `PATCH`: `/api/answers/:id` - Edit an answer

• `DELETE`: `/api/answers/:id` - Delete an answer

• `GET`: `/api/questions/:question_id/answers` - Get all answers to a question

### `comments`

• `POST`: `/api/comments` - Post a comment

• `PATCH`: `/api/comments/:id` - Edit a comment

• `DELETE`: `/api/comments/:id` - Delete a comment

• `GET`: `/api/questions/:question_id/comments` - Get all comments to a question

### `topics`

• `GET`: `/api/topics` - Get all topics