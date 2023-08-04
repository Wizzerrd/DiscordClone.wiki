# Postgres Database Schema #

## `users` ##
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `bio`             | text      | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* has many `messages`
* has many `friends` (reference to key `user_id`) `through: :relationships`
* has many `channels` and `servers` `through: :memberships`

## `memberships` ##
| column name                 | data type | details                             |
|-----------------------------|-----------|-------------------------------------|
| `id`                        | bigint    | not null, primary key               |
| `user_id`                   | bigint    | not null                            |
| `channel_id` or `server_id` | bigint    | not null, `unique: {scope: :user_id}` |
* belongs to a `user`
* belongs to either a `channel` or `server`

## `channels` ##
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| `id`        | bigint    | not null, primary key                 |
| `title`     | string    | not null, `unique: {scope: :server_id}` |
| `server_id` | bigint    |                                       |
* belongs to a `server` (optional)
* has many `memberships`
* has many `buckets`
* has many `messages` `through: :buckets`

## `buckets` ##
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `date`      | date      | not null              |
* belongs to a `channel`
* has many `messages`

## `messages` ##
| column name | data type | details                                         |
|-------------|-----------|-------------------------------------------------|
| `id`        | bigint    | not null, primary key                           |
| `author_id` | bigint    | not null, `foreign_key: {to_table: :users}`       |
| `bucket_id` | bigint    | not null, foreign_key                           |
| `body`      | text      | not null (will allow null if media can be sent) |
* belongs to an `author`, a reference to a `user_id` key
* belongs to a `bucket`

## `servers` ##
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `title`     | string    | not null              |
* has many `memberships`
* has many `channels`

## `relationships` ##
| column name              | data type | details                                                                |
|--------------------------|-----------|------------------------------------------------------------------------|
| `id`                     | bigint    | not null, primary key                                                  |
| `lover_id` or `hater_id` | bigint    | not null, `foreign_key: {to_table: :users}`, `unique: {scope: :target_id}` |
| `target_id`              | bigint    | not null, `foreign_key: {to_table: :users}`                              |
* belongs to a `lover` as a `friend`, or belongs to a `hater` as a `blocker`
* belongs to a `target` `user`
