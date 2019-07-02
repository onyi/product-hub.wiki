## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - Search by username
* `POST /api/users` - Create new user (sign up)
* `PATCH /api/users/:id` - Update current user profile

### `session`
* `POST /api/session` - Create new session (sign in)
* `DELETE /api/session` - Delete current session (sign out)

### `products`
* `POST /api/products` - Create new post (new product); filter by data/params
* `PATCH /api/products/:id` - Modify existing post (must be created by current login user)
* `GET /api/products` - Search post (product)
* `GET /api/products/:id` - Get post detail

### `productUpvotes`
* `POST /api/product/:id/upvotes` - User upvotes a product
* `DELETE /api/product/:id/upvotes` - User undo upvote for a product


### `productDiscussions`
* `POST /api/product/:id/discussions` - User creates a discussion to a product post
* `DELETE /api/product/:id/discussions` - User removes a discussion from product post



### `productDiscussionUpvotes`
* `POST /api/discussion/:id/upvotes` - User upvotes a discussion
* `DELETE /api/discussion/:id/upvotes` - User undo upvote for a discussion
