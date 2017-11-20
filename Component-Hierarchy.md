# React Component Hierarchy
## Functional Component Hierarchy

* Root
  * App
    * NavBar
    * MainPage
    * Footer
## NavBar
* NavBar
  * Components:
    * SessionButtonsContainer + SessionButtons
    * State: session
Note: All other components are rendered inside of MainPage

## Pictures

* PictureIndexContainer + PictureIndex

  * Route: /#/
  * State: pictures
  * Components:
    * PictureIndexItem
      * State: pictures[:id]
* ProfileIndexContainer + ChirpIndex

  * Route: /#/users/:userId
  * State: chirps, users
  * Components:
    * ChirpIndexItem
      * State: chirps[:id], users[:id], ui
* PictureShowContainer + PictureShow

  * Route: /#/pictures/:pictureId
  * State: pictures[:id],user[:id],project[:id]
* PictureFormContainer + PictureForm

  * Route: /#/pictures/new
  * State:errors.pictureForm
## Session

* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login
## UsersSearch

* UserSearchIndexContainer + UserSearchIndex
  * Route: /#/
  * State: ui
  * Components:
    * UserSearchIndexItem
      * State: none (will be made with separate ajax)