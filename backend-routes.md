# HTML
* `GET / - StaticPagesController#FrontendIndex`

# API Endpoints
### `Users`
* `GET /api/users` 
* `POST /api/users` - create an account
* `PUT /api/users` - edit name, bio, email

### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Followings
* `POST /api/posts/:user_id/followings` - follow
* `DELETE /api/posts/:user_id/followings` - unfollow

### Posts
* `GET /api/posts`
* `GET /api/posts/:id`
* `POST /api/posts` - upload a post
* `PATCH /api/posts/:id` - edit an existing post
* `DELETE /api/posts/:id` - deleting an existing post 

### Likes
* `POST /api/posts/:user_id/likes` 
* `DELETE /api/posts/:user_id/likes`

### Comments
* `GET /api/comments`
* `GET /api/comments/:id`
* `POST /api/comments`
* `PATCH /api/comments/:id`
* `DELETE /api/comments/:id`

