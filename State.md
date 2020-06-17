```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'chesterposter',
        email: 'chesterposter@gmail.com'
      },
      2: {
        id: 2,
        username: 'layback4365',
        email: 'layback4365@gmail.com',
      }
    },
    posts: {
      4: {
        id: 1,
        type: 'text',
        body: 'I love eating chips',
        author_id: 1,
      },
      8: {
        id: 8,
        type: 'image',
        body: null,
        author_id: 1
      },
      23: {
        id: 23,
        type: 'video',
        body: null,
        author_id: 2
      }
    },
    likes: {
      3: {
        id: 3,
        post_id: 4,
        user_id: 2,
      },
      10: {
        id: 10,
        post_id: 8,
        user_id: 2
      },
      47: {
        id: 47,
        post_id: 23,
        user_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}



```