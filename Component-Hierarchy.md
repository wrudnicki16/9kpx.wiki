# React Component Hierarchy
## Functional Component Hierarchy
* `Root`
  * `App`
    * `Nav Bar`
    * `Main Page`
## Nav Bar
* Nav Bar
  * Components
    * `NavBarContainer` + `NavBar`
      * State: `session`
    * `PhotosIndexContainer` + `PhotosIndex` (all photos)

## Users
* `UserProfContainer` + `UserProf`
  * Route: `/users/:username`
  * State: `users`, `photos`
  * Components:
    * `ProfLikePhotos`
    * `ProfMyPhotos`
  
## Photos
* `PhotoShowContainer` + `PhotoShow`
  * Route: `/photos/:photoId`
  * State: `photos`, `comments` (later)
  * Components:
    * `PhotoFullScreen`
    * `CommentsIndex` (later)
* `PhotoFormContainer` + `PhotoForm`
  * Route: `/photos/new`
  * State: `errors.photoForm`, `photos`
* `PhotoHomeContainer` + `PhotoHome` (specific liked/followed photos)
  * Route: `/` (protected)
  * State: `users`, `photos`
  * Components:
    * `PhotoLike`
    * `UserFollow`
    * `UserProf`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`