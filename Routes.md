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
* `GET /api/photos` - returns relevant photos (filtered by data/params)
* `GET /api/photos/:id` - returns a photo
* `POST /api/photos` - uploads a photo
* `PATCH /api/photos/:id` - edits a photo
* `DELETE /api/photos/:id` - deletes a photo
### `follows`
* `POST /api/follows/:userId` - follow a user
* `DELETE /api/follows/:userId` - unfollow a user
### `likes`
* `POST /api/likes/:photoId` - like a photo
* `DELETE /api/likes/:photoId` - unlike a photo

## Frontend Routes
* `/login` - has limit 20 of all photos below, same with signup.
* `/signup`
* `/` - specialized photos index, homepage
* `/photos/new` - upload a new photo
* `/photos/:photoId` - photo show
* `/users/:username` - profile page