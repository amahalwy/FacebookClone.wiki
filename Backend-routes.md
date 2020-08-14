## HTML
  * `GET / => StaticPagesController#root`

***

## API Endpoints
 ###  **`users`**
   * `POST /signup: sign up page
  * `GET /users/:id`: user show page/profile page

***

 ###  **`session`**
  * `POST /api/session`: log in
  * `DELETE /api/session`: log out

***

 ###  **`posts`**  
  * `GET /feed`: index of user's friends' posts
  * `GET /api/users/:userId`: index of user's post on user show page (profile page)
  * `POST /api/users/:userId/posts`: create post
    * // Should be broken down into two ways: creating post on own page or on feed
  * `PATCH /api/users/:userId/posts/:id`: edit post
    * // Should be broken down into two ways: editing post on own page or on feed
  * `DELETE /api/users/:userId/posts/:id`: delete post
    * // Should be broken down into two ways: delete post on own page or on feed

  #### Notes
  * // Posts would be on a user's wall; routes nested into user
  * // Handling feed would be done on a /feed route, showing all posts from friends
  * // All posts of a specific user would be on the user's show page

***

 ###  **`comments`**
  * `POST /api/users/:userId/posts`: create comment
  * `PATCH /api/users/:userId/posts/:postId`: edit comment
  * `DELETE /api/users/:userId/posts/:postId`: delete comment

  #### Notes
  * // Posts would be on walls/feed, comments on posts

***

 ###  **`friends`**
  * // Pre-Notes
    * // Needs a review/chat with Joe on how to go about this
  * `GET /api/users/:userId/friends`: retrieve friends list for a user
    * // To be rendered on the "/feed" page and/or user page
  * `POST /api/users/:userId/friends`: add friend on that user's profile page 
  * `DELETE /api/users/:userId/friends/:friendId`: remove friend on that user's profile page 
