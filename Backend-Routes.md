# Backend Routes 

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints 
### `users`
* `GET /api/users` - returns all users to filter for search
* `POST /api/users` - allows new user sign up
* `GET /api/users/:id` - returns information on a particular user 
* `PATCH /api/users/:id` - edits user 
* `DELETE /api/users/:id` - bonus: deletes user (if user is current user)
### `session`
* `POST /api/session` - log in: returns the current users information
* `DELETE api/session` - log out: returns to log in page
### `connections`
* `GET /api/users/:id/connections` - returns all connections for a user
* `POST /api/users/:id/connections/:connections_id` - adds a connection
* `DELETE /api/users/:id/connections/:connections_id` - deletes a connection
### `posts`
* `GET /api/posts` - returns all posts from the connected users
* `POST /api/user/:id/posts` - adds a new post
* `PATCH /api/posts/:id` - edits existing post
* `DELETE /api/posts/:id` - removes post
### `likes`
* `POST /api/comments/:id/likes` - likes a comments 
* `POST /api/posts/:id/likes` - likes a post 
* `DELETE /api/likes/id` - unlikes a post/comment
### `comments`
* `GET /api/posts/:id/comments` - returns all comments on a post
* `POST /api/posts/:id/comments` - adds a new comment to a post
* `PATCH /api/posts/:id/comments/:comments_id` - edits existing comment
* `DELETE /api/comments/:id` - removes comment
### `experience`
* `GET /api/user/:id/experiences` - returns all experience information on a user
* `POST /api/user/:id/experiences` - adds a new experience 
* `PATCH /api/user/:id/experiences/:experience_id` - edits existing experience
* `DELETE /api/experience/:id` - removes experience
### `education`
* `GET /api/user/:id/education` - returns all education information on a user
* `POST /api/user/:id/education` - adds a new education 
* `PATCH /api/user/:id/education/:education_id` - edits existing education
* `DELETE /api/education/:id` - removes education

