## Frontend Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `VideoIndex`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `ChirpIndex`
    + `ChirpIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `VideoIndex`
    + `VideoIndexItem`
+ `/videos/new`
  + `VideoForm`
+ `/videos/:videoId`
  + `VideoShow`
  + `CommentIndex`
    + `CommentIndexItem`
+ `/videos/:videoId/edit`
  + `VideoForm`
+ `/comments/new`
  + `CommentForm`
