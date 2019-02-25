<!--  -->

# HTML

## `login`

`GET /` `StaticPagesController#root`

# API Endpoints

## `users`

* `GET /api/users` -returns `id`, `username` and `email` of each `User`

* `GET /api/users/:userId` - returns a specific users `id`. `username` and `email`

* `POST /api/users` - creates a user

## `session`

* `POST /api/session` - Log In

* `DELETE /api/session` - Log Out

## `posts`

* `GET /api/posts`  - returns relavant posts (filtered by data/params)

* `GET /api/posts/:id` - returns a specific post

* `POST /api/posts` - creates a post

* `PATCH /api/posts/:id` - edits a post

* `DELETE /api/posts/:id` - removes a post


## `likes`

* `POST /api/likes` - adds a like

* `DELETE /api/likes` - removes a like

## `commments`

* `GET /api/comments` - returns all of a posts comments

* `GET /api/comments/:id` - returns a specific comment

* `POST /api/comments` - adds a comment

* `PATCH /api/comments` - edits a comment

* `DELETE /api/comments` - removes a comment

## `follows`

* `POST /api/follows` - adds a follow

* `DELETE /api/follows` - removes a follow





