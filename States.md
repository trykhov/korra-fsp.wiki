```js
{
  entities: {
     users: {
       1: {
           id: 1,
           username: "thanos",
          },
       2: {
           id: 2,
           username: "joker",
          },
       3: {
           id: 3,
           username: "merlin",
          },
       4: {
           id: 4,
           username: "megatron",
          }
     },
     questions: {
       1: {
           id: 1,
           text: "Where is the batman?",
           user_id: 2,
           topic_id: 1
          },
       2: {
           id: 2,
           text: "Who is the batman?",
           user_id: 2,
           topic_id: 1
          },
       3: {
           id: 1,
           text: "Where are the infinity stones?",
           user_id: 1,
           topic_id: 5
          }
     },
     answers: {
       1: {
           id: 1,
           text: "No one knows",
           user_id: 4,
           topic_id: 1,
           question_id: 1
          },
       2: {
           id: 2,
           text: "There are two on Earth",
           user_id: 4,
           topic_id: 2,
           question_id: 3
          }
     },
     comments: {
       1: {


     }
....
  },
  session: {
     user: {
        id: 3
     }
  },
  errors: {
    sessions: []
  } 
}
```