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

* `GET /api/pictures/:id `- returns picture details
* `POST /api/projects/project_id/pictures` - creates a picture
* `DELETE /api/pictures/:id` - remove a picture
### `projects`

* `GET /api/users/:userId/projects` - returns all projects of this user
* `GET /api/users/:userId/projects/:id `- returns pictures in this project
* `POST /api/projects` - creates a project
* `DELETE /api/projects/:id` - remove a project
### `favorites`

* `POST /api/likes` - like a picture
* `DELETE /api/likes` - unlike a picture
## `tags`

* `GET /api/tags` - returns all tags
* `GET /api/tags/:tag_id` - returns pictures under this tag

Note: likes does not include a `GET` route because we will have these routes render the `api/picture/show.json.jbuilder` view. See Sample State.

### '

## Frontend Routes

* `/login`
* `/signup`
* `/home` - homepage
* `/users/:userId` - user profile
* `/users/:userId/edit` - edit user profile
* `/pictures/new` - create a picture
* `/pictures/:pictureId` - picture show
* `/projects/new` -create a project
* `/projects/:projectId` - project show

Note: only designers can create pictures and projects. non-designers will only be allowed to view and like pictures.