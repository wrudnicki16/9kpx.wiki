# Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit image_url / other default info.
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `photos`
* `GET /api/users/:userId/photos` - returns relevant photos (filtered by data/params)
* `GET /api/users/:userId/photos/:id` - returns a photo
* `POST /api/users/:userId/photos` - uploads a photo
* `PATCH /api/users/:userId/photos/:id` - edits a photo
* `DELETE /api/users/:userId/photos/:id` - deletes a photo
### `follows`
* `POST /api/users/:userId/follows` - follow a user
* `DELETE /api/users/:userId/follows/:followId` - unfollow a user
### `likes`
* `POST /api/photos/:photoId/likes` - like a photo
* `DELETE /api/photos/:photoId/likes/:likeId` - unlike a photo

## Frontend Routes
* `/login` - has limit 20 of all photos below, same with signup.
* `/signup`
* `/` - specialized photos index, homepage
* `/photos/new` - upload a new photo
* `/photos/:photoId` - photo show
* `/users/:username` - profile page