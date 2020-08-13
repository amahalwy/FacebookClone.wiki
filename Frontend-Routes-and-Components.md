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
  * `PostIndex`
    * `PostIndexItem`
* `/feed or /users/:userId`; if on own wall
  * `PostForm`
    * `CommentForm`; can comment on post
    * `CommentIndex`; show all comments
      * `CommentIndexItem`
* Editing forms could be done on post from feed or post from user's wall