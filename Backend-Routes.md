## Root Page
* `GET` / - `StaticPagesController#root`

## API Endpoints
### users
* `POST /api/users` sign up

### sessions
* `POST /api/session` sign in
* `DELETE /api/session` sign out

### projects
* `GET /api/projects` returns all of the current user's projects
* `GET /api/projects/:id` returns all project info (name, due_date, tasks) with `id`
* `POST /api/projects` creates a project
* `PATCH /api/projects/:id` updates project with `id`
* `DELETE /api/projects/:id` deletes project with `id`


### tasks