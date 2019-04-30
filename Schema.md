## `users`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `team_id` | integer | not null
| `username` | string | not null, indexed, unique
| `email` | string | not null, indexed, unique
| `first_name` | string | not null
| `last_name` | string | not null
| `password_digest` | string | not null
| `session_token` | string | not null, indexed, unique

* `team_id` references `teams`

## `projects`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `owner_id` | integer | not null, indexed, foreign key
| `team_id` | integer | not null, indexed, foreign key
| `name` | string | not null
| `completed` | boolean | not null
| `description` | text | |
| `due_date` | date | |


* `owner_id` references `users`
* `team_id` references `teams`

## `tasks`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `creator_id` | integer | not null, indexed, foreign key
| `assignee_id` | integer | indexed, foreign key
| `project_id` | integer | not null, indexed, foreign key
| `name` | string | not null
| `completed` | boolean | not null
| `description` | text | |
| `due_date` | date | |


* `creator_id` references `users`
* `assignee_id` references `users`
* `project_id` references `projects`

## `teams`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `name` | string | not null

## `team_members`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `member_id` | integer | not null
| `team_id` | integer | not null

* `member_id` references `users`
* `team_id` references `teams`
