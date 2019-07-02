## `Components Organization`

* `Root`
  * `App`
    * `NavBar`
    * `Main Component`
      * `Proudct`
        * `Discussion`
    * `Footer`



## `Routes`

* `/` (Main entry path for both logged in and anonymous user)
  * `Splash`
* `/login` Login Page
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/posts`
  * `PostIndex`
    * `PostItem`
* `/posts/:postId`
  * `PostShow`
* `/posts/:postId/edit`
  * `PostEdit`
* `/posts/:postId/comment`
  * `PostCommentForm`
* `/users`
  * `UserIndex`
* `/users/:userId`
  * `ProfileComponent`
  * `UpvotePostIndex`
    * `PostItem`
* `/users/:userId/post`
  * `PostIndex`
