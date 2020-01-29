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
| single         | boolean       | not null                  |
| genre          | string        | not null, indexed         |
| artist_id      | integer       | not null, indexed         |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |
* `artist_id` references `artists`
* index on `artist_id`

## `tracks`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| name           | string        | not null, indexed         |
| album_id       | integer       | not null, indexed         |
| artist_id      | integer       | not null, indexed         |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |
* `album_id` references `albums`
* `artist_id` references `artists`
* index on `album_id`
* index on `artist_id`
* `add_index :tracks, [:artist_id, :name], unique: true`

## `comments`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| body           | text          | not null                  |
| track_id       | integer       | not null, indexed         |
| user_id        | integer       | not null, indexed         |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |
* index on `track_id`
* index on `user_id`