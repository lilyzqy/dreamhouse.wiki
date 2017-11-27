# Routes
## HTML

* `GET /` `StaticPagesController#root`
## API Endpoints

### `users`

* `GET /api/users` - returns all users
* `GET /api/users/:id` - returns the user information
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update user
### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `pictures`

* `GET /api/pictures `- returns all pictures
* `GET /api/pictures/:id `- returns picture details
* `POST /api/projects/project_id/pictures` - creates a picture
* `DELETE /api/pictures/:id` - remove a picture
### `projects`

* `GET /api/users/:userId/projects` - returns all projects of this user
* `GET /api/projects/:id `- returns pictures in this project
* `POST /api/projects` - creates a project
* `DELETE /api/projects/:id` - remove a project
### `favorites`

* `POST /api/favorites` - like a picture
* `DELETE /api/favorites` - unlike a picture
## `tags`

* `GET /api/tags` - returns all tags
* `GET /api/tags/:tag_id` - returns pictures under this tag

#`tagging`

* `POST /api/taggings` - tag a picture

Note: favorite does not include a `GET` route because we will have these routes render the `api/picture/show.json.jbuilder` view. See Sample State.

### '

## Frontend Routes

* `/login`
* `/signup`
* `/home` - homepage
* `/users/:userId` - user profile
* `/users/:userId/edit` - edit user profile
* `projects/:projectId/pictures/new` - create a picture
* `/pictures/:pictureId` - picture show
* `/projects/new` -create a project
* `/projects/:projectId` - project show

Note: only designers can create pictures and projects. non-designers will only be allowed to view and like pictures.