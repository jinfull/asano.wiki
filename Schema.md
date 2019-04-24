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

* user "belongs to" a team, can make this optional or required after first-time log-in
* user "has many" tasks

## `projects`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `owner_id` | integer | not null, indexed, foreign key
| `team_id` | integer | not null, indexed, foreign key
| `name` | string | not null
| `completed` | boolean | not null
| `description` | text | |
| `due_date` | datetime | |
| `created_at` | datetime | not null
| `updated_at` | datetime | not null


* project "belongs to" a user (owner)
* a project "has many" tasks

## `tasks`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `creator_id` | integer | not null, indexed, foreign key
| `assignee_id` | integer | indexed, foreign key
| `project_id` | integer | not null, indexed, foreign key
| `name` | string | not null
| `completed` | boolean | not null
| `description` | text | |
| `due_date` | datetime | |
| `created_at` | datetime | not null
| `updated_at` | datetime | not null


* tasks "belong to" a project (can't have a free floating task)
* tasks "belong to" a user (assignee)
* tasks "belong to" a user (creator)
* tasks "has many" subtasks (might be out of scope / bonus feature)

## `teams`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `name` | string | not null
| `created_at` | datetime | not null
| `updated_at` | datetime | not null


* team "has many" users
* team "has many" projects
