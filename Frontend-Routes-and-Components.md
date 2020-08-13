* `/`
  * Splashpage
* `/signup`
  * `Sessionform`
* `/login`
  * `Sessionform`
* `/feed`
  * `PostIndex`
    * `PostIndexItem`
  * `FriendIndex`
    * `FriendIndexItem`
* `/users/:userId`
  * `Profile`
* `/feed or /users/:userId`; if on own wall
  * `PostForm`
    * `CommentForm`; can comment on post
    * `CommentIndex`; show all comments
      * `CommentIndexItem`
