``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
          username: "",
          wallPosts: [],
          postComments: [],       
          wall_id: 1
      },
      2: {
        id: 2,
          username: "",
          wallPosts: [],
          postComments: [],
      }
    },
    comments: {
      1: {
        id: 1,
          body: "",
          post_id: 1,
          author_id: 1
      },
      2: {
        id: 2,
          body: "",
          post_id: 2,
          author_id: 2
      }
    },
    posts: {
      1: {
        id: 1,
          body: "",
          wall_id: 1,
          author_id: 1,
          comments: []
      },
      2: {
        id: 1,
          body: "",
          wall_id: 2,
          author_id: 2,
          comments: []
      }
    }
  },
  ui: {
    * Not sure yet
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post Validation errors"],
    commentForm: ["Comment Validation erros"]

  },
  session: { currentUserId: 1 }
}

* Single Page vs. multi page will change this state schema
```