## `users`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `team_id` | integer | not null
| `username` | string | not null, indexed, unique
| `email` | string | not null, indexed, unique
| `first_name` | string | not null
| `last_name` | string | not null
| `password_digest` | string | not null
| `session_token` | string | not null, indexed, unique
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

* user belongs to a team, can make this optional or required after first-time log-in

## `projects`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `user_id` | integer | not null, indexed, foreign key
| `description` | text | |
| `due_date` | datetime | |

* depending on desired functionality, a project could "belong to" a user (owner)

## `tasks`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `user_id` | integer | indexed, foreign key
| `project_id` | integer | not null, indexed, foreign key
| `description` | text | |
| `due_date` | datetime | |



* tasks belong to a project (can't have a free floating task)
* tasks can optionally have an assignee
* tasks can "have many" subtasks (bonus feature?)

## `teams`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `user_id` | integer | not null, indexed, foreign key

* team has many users
