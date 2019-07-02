## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

`users`
* `GET /api/users` - Search by username
* `POST /api/users` - Create new user (sign up)

`session`
* `POST /api/session` - sign in 
* `DELETE /api/session` - sign out

`posts`
* `POST /api/posts` - Create new post (new product); filter by data/params
* `PATCH /api/posts/:id` - Modify existing post (must be created by current login user)
* `GET /api/posts` - Search post (product)
* `GET /api/posts/:id` - Get post detail

`postUpvotes`
* `POST /api/post/:id/upvotes` - User upvote a post
* `DELETE /api/post/:id/upvotes` - User undo upvote for a post

`PostComments`
* `POST /api/post/:id/upvotes` - User upvote a post
* `DELETE /api/post/:id/upvotes` - User undo upvote for a post
