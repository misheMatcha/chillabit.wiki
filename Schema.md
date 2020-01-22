# Database Schema

## `users`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| username       | string        | not null, indexed, unique |
| email          | string        | not null, indexed, unique |
| password_digest| string        | not null                  |
| session_token  | string        | not null, indexed, unique |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `artists`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| name           | string        | not null, indexed, unique |
| listner_id     | integer       | not null, indexed         |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |
* `listner_id` references `users`
* index on `listener_id`

## `album`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| name           | string        | not null, indexed         |
| single         | boolean       | not null, indexed         |
| artist_id      | integer       | not null, indexed, unique |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |
* `artist_id` references `artists`
* index on `artist_id, unique: true`

## `tracks`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| name           | string        | not null, indexed, unique |
| album_id       | integer       | not null, indexed, unique |
| artist_id      | integer       | not null, indexed, unique |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |
* `album_id` references `albums`
* `artist_id` references `artists`
* index on `album_id, unique: true`
* index on `artist_id, unique: true`

## `genre`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |