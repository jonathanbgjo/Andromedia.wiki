# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `videoss`
+ `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
+ `GET /api/videos/:id` - returns video
+ `POST /api/videos` - creates a video
+ `PATCH /api/videos/:id` - edit a video
+ `DELETE /api/videos/:id` - remove a video

### `likes`
+ `POST /api/videos/:video_id/likes` - like a video
+ `DELETE /api/videos/:video_id/likes` - unlike a video

### `comments`
+ `POST /api/videos/:video_id/comments` - comment on a video
+ `GET /api/videos/:video_id/comments` - get all comments on a video     #Can you double check this one Zach!
+ `DELETE /api/videos/:video_id/comments` - delete comment on a video

Note: likes does not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](sample-state).