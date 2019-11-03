# DB Schema

## `users`
| column name       | data type | details                 |
|-------------------|-----------|-------------------------|
| `id`              | integer   | not null                |
| `username`        | string    | not null, index, unique |
| `email`           | string    | not null, index, unique |
| `password_digest` | string    | not null                |
| `session_token`   | string    | not null, index, unique |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |

## `posts`

| column name  | data type | details         |
|--------------|-----------|-----------------|
| `id`         | integer   | not null        |
| `caption`    | string    |                 |
| `user_id`    | integer   | not null, index |
| `created_at` | datetime  | not null        |
| `updated_at` | datetime  | not null        |

* `user_id` references `users` table 

## `comments`

| column name        | data type | details         |
|--------------------|-----------|-----------------|
| `id`               | integer   | not null        |
| `body`             | string    | not null        |
| `post_id`          | integer   | not null, index |
| `user_id`          | integer   | not null, index |
| `parent_comment_id`| integer   |                 |
| `created_at`       | datetime  | not null        |
| `updated_at`       | datetime  | not null        |

* `user_id` references `users` table
* `post_id` references `posts` table
* `parent_comment_id` is NULL if it's a top level comment (`optional: true` in validations)

## `likes`

| column name     | data type | details         |
|-----------------|-----------|-----------------|
| `id`            | integer   | not null        |
| `user_id`       | integer   | not null, index |
| `likeable_id`   | integer   | not null        |
| `likeable_type` | string    | not null        |
| `created_at`    | datetime  | not null        |
| `updated_at`    | datetime  | not null        |

* polymorphic -- post and comment `has_many` likes
* unique `user_id`, `likeable_id`, `likeable_type` combo -- disallow multiple likes for one post/comment.

## `followers`

| column name   | data type | details         |
|---------------|-----------|-----------------|
| `id`          | integer   | not null        |
| `user_id`     | integer   | not null, index |
| `follower_id` | integer   | not null, index |
| `created_at`  | datetime  | not null        |
| `updated_at`  | datetime  | not null        |

* unique combination index on `user_id` and `follower_id` -- prevent following twice
* self joins establishing relationship between users
* both keys refer to users table

###  todo: Saving photos to collection. 

