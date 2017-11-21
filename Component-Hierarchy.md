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
* PictureDetailContainer + PictureDetail

  * Route: /#/pictures/:pictureId
  * State: picture[:id], tags, users
  * Components:
    * PictureItem
      * State: pictures[:id]
    * PictureInfo
      * State: picture.project, picture.tags
    * AuthorInfo
      * State: picture.owner

## User
* UserProfileContainer + UserProfile

  * Route: /#/users/:userId
  * State: pictures[:id],user[:id],project[:id]
  * Components:
    * DesignerInfo
    
      * State: user[:id]
    * ProjectIndex 

      * State: user[:id],user.projects
      * Components:
        * ProjectIndexItem
        * State: project[:id]  
    * ProjectPictures

      * Route: /#users/:userId/projects/:projectId
      * State: project.pictures
      * Components:
        * ProjectPictureItems
          * State: pictures
    * UserFavPictures
       
      * Route: /#users/:userId/favs
      * State: pictures
      * Components:
        * TagsNav
          * State: tags
        * FavPictureIndex
          * State: pictures
          * Components:
            * FavPictureIndexItems
              * State: picture[:id] 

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