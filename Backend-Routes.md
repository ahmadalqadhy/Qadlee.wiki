## HTML

* `GET` `StaticPagesController#root`

## API Endpoints

## `users`

* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `GET /api/users/:id` - returns user's profile and posts
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `posts`

* `GET /api/posts` - returns relevant posts
* `GET /api/users/:id` - returns a post
* `POST /api/users` - creates a post
* `DELETE /api/users/:id` - deletes a post

## `likes`
* `POST /api/posts/:post_id/likes` likes a post
* `DELETE /api/posts/:post_id/likes` unlikes a post

## `follows`
* `POST /api/posts/:user_id/follows` follows a user
* `DELETE /api/posts/:user_id/follows` unfollows a user
