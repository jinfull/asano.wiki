## HTML
* `GET` / - `StaticPagesController#root`

## API Endpoints
### users
* `POST /api/users` sign up
* `GET /api/users/:id` return user profile page with `id`

### sessions
* `POST /api/session` sign in
* `DELETE /api/session` sign out

### projects
* `GET /api/projects` returns all of the current user's projects
* `GET /api/projects/:id` returns project info page with `id`
* `POST /api/projects` creates a project
* `PATCH /api/projects/:id` updates project with `id`
* `DELETE /api/projects/:id` deletes project with `id`

### tasks
* `POST /api/projects/:id/tasks` creates task nested under project with `id`
* `GET /api/tasks/:id` returns all task info page with `id`
* `PATCH /api/tasks/:id` updates task with `id`
* `DELETE /api/tasks/:id` deletes task with `id`

### teams
* `POST /api/teams` creates team
* `GET /api/teams/:id` returns team page with `id`

### team_members
* `POST /api/team_members` creates a team_member
* `DELETE /api/team_members` removes a team_member