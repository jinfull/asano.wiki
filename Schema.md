## `users`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `username` | string | not null, indexed, unique
| `email` | string | not null, indexed, unique
| `first_name` | string | not null
| `last_name` | string | not null
| `team_id` | integer | not null
| `password_digest` | string | not null
| `session_token` | string | not null, indexed, unique
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

## `projects`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `user_id` | integer | not null, indexed, foreign key

## `tasks`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `user_id` | integer | not null, indexed, foreign key

## `teams`

| column_name | data_type | details |
| --- | --- | --- |
| `id` | integer | not null, unique, primary key
| `user_id` | integer | not null, indexed, foreign key

* team has many users
