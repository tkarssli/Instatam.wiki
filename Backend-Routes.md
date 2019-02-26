<!--  -->

# HTML

## `login`

`GET /` `StaticPagesController#root`

# API Endpoints

## `users`

* `GET /api/users` -returns `id`, `username` and `email` of each `User`

* `GET /api/users/:user_id` - returns a specific users `id`. `username` and `email`

* `GET /api/users/:user_id/posts` -returns all posts made by a user

* `POST /api/users` - creates a user

* `POST /api/users/:user_id/follows` - adds a follow

* `DELETE /api/users/:user_id/follows` - removes a follow

## `session`

* `POST /api/session` - Log In

* `DELETE /api/session` - Log Out

## `posts`

* `GET /api/posts`  - returns relevant posts (filtered by data/params)

* `GET /api/posts/:id` - returns a specific post

* `POST /api/posts` - creates a post

* `PATCH /api/posts/:id` - edits a post

* `DELETE /api/posts/:id` - removes a post

* `POST /api/posts/:id/likes` - adds a like

* `DELETE /api/likes` - removes a like

## `commments`

* `GET /api/comments` - returns all of a posts comments

* `GET /api/comments/:id` - returns a specific comment

* `POST /api/comments` - adds a comment

* `PATCH /api/comments` - edits a comment

* `DELETE /api/comments` - removes a comment

## `follows`







