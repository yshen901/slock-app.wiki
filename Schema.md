# Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `workspaces`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| name        | string    | not null, indexed, unique |
| address     | string    | not null, indexed, unique |
| description | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on `name, unique: true`
* index on `address, unique: true`

## `channels`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| name        | string    | not null, indexed, unique |
| type        | string    | not null                  |
| description | text      | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on `name, unique: true`

## `messages`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| user_id     | string    | not null, indexed, foreign key |
| channel_id  | string    | not null, indexed, foreign key |
| message     | text      | not null                       |
| pinned      | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `users`
* `channel_id` references `channels`

## `message_reacts`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| user_id     | string    | not null, indexed, foreign key |
| message_id  | string    | not null, indexed, foreign key |
| reaction    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `users`
* `message_id` references `messages`

## `workspace_users`
| column name  | data type | details                           |
|--------------|-----------|-----------------------------------|
| id           | bigint    | not null, primary key             |
| workspace_id | string    | not null, indexed, foreign key    |
| user_id      | string    | not null, indexed, foreign key    |
| logged_in    | boolean   | not null, indexed, default: false |
| created_at   | datetime  | not null                          |
| updated_at   | datetime  | not null                          |
* `workspace_id` references `workspaces`
* `user_id` references `users`

## `workspace_channels`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | bigint    | not null, primary key          |
| workspace_id | string    | not null, indexed, foreign key |
| channel_id   | string    | not null, indexed, foreign key |
| admin        | boolean   | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `workspace_id` references `workspaces`
* `channel_id` references `channels`