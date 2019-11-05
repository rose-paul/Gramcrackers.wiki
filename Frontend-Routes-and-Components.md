# Components
* `Root`
  * `App`
    * `NavBar` (when logged in)
    * main component

# Routes
* `/main` -- protected route
  * `Feed`
* `/{username}`
  * `ProfileComponent`
* `/login` -- auth route
  * `SessionForm`
* `/signup` -- auth route
  * `SessionForm`
* `/post/new` 
  * `PostForm`
* `/post/:postId`
  * `PostShow`
* `/post/:postId/edit`
  * `PostForm`
* `/{username}/followers`
  * `FollowerIndex`
* `/{username}/following`
  * `FollowingIndex`

