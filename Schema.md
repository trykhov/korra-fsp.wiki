## users
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| password_digest | string    | not null, unique      |
| session_token   | string    | not null, unique      |


## questions
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| topic_id    | integer   | not null, foreign key |
| text        | string    | not null              |

## answers
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| topic_id    | integer   | not null, foreign key |
| question_id | integer   | not null, foreign key |
| text        | text      | not null              |

## comments
| column name | data type | details  |
|-------------|-----------|----------|
| id          | integer   | not null, primary key |
| text        | text      | not null |
| question_id | integer   | not null |
| user_id     | integer   | not null |

## topics
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |