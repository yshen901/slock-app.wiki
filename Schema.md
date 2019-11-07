# Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`

## `workspaces`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | intetger  | not null, primary key     |
| address     | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on `address, unique: true`

## `channels`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null, indexed, unique      |
| workspace_id | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* index on `[name, workspace_id]`, unique: true
* `workspace_id` references `workspaces`

## `messages`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | string    | not null, indexed, foreign key |
| channel_id  | string    | not null, indexed, foreign key |
| content     | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `users`
* `channel_id` references `channels`

## `workspace_users`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | bigint    | not null, primary key          |
| workspace_id | string    | not null, indexed, foreign key |
| user_id      | string    | not null, indexed, foreign key |
| logged_in    | boolean   | not null, default: false       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `workspace_id` references `workspaces`
* `user_id` references `users`
* index on `[workspace_id, user_id]`, unique: true