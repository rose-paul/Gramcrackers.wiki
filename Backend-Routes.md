# HTML

* `GET` `StaticPagesController#root`

# API Endpoints

## `users`

* `GET /api/users` -- search for users
* `POST /api/users` -- sign up

## `session`

* `POST /api/session` -- login
* `DELETE /api/session` -- logout

## `posts`

* `GET /api/posts/:id` -- show page for specific post on profile
* `POST /api/posts` -- make a post
* `PATCH /api/posts/:id` -- edit a post
* `DELETE /api/posts/:id` -- delete a post

## `comments`

* `POST /api/posts/:post_id/comments` -- make a comment on a post
* `DELETE /api/posts/:post_id/comments` -- delete a comment on a post

## `likes`

* `POST /api/posts/:post_id/likes` -- like a post
* `DELETE /api/posts/:post_id/likes` -- unlike a post
* `POST /api/comments/:comment_id/likes` -- like a comment
* `DELETE /api/comments/:comment_id/likes` -- unlike a comment

## `following`

* `POST /api/users/:user_id/follow` -- follow a user
* `DELETE /api/users/:user_id/follow` -- unfollow a user