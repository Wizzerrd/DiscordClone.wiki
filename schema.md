# Postgres Database Schema #

### `users` ###
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `bio`             | text      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* has many `messages`
* has many `friends` (reference to key `user_id`) `through: :relationships`
* has many `channels` and `servers` `through: :memberships`

### `memberships` ###
| column name                 | data type | details                             |
|-----------------------------|-----------|-------------------------------------|
| `id`                        | bigint    | not null, primary key               |
| `user_id`                   | bigint    | not null                            |
| `membership_type`           | string    | not null                            |
| `membership_id` | bigint | not null, `unique: {scope: :user_id, :membership_type}` |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* belongs to a `user`
* belongs to either a `channel` or `server`

### `channels` ###
| column name  | data type | details                          |
|--------------|-----------|----------------------------------|
| `id`         | bigint    | not null, primary key            |
| `title`      | string    | not null                         |
| `server_id`  | bigint    |                                  |
| `owner_id`   | bigint    |                                  |
| `created_at` | datetime  | not null                         |
| `updated_at` | datetime  | not null                         |
* belongs to a `server` (optional)
* belongs to an `owner` (reference to key `user_id`)(optional)
* has many `memberships`
* has many `messages` 

### `messages` ###
| column name | data type | details                                         |
|-------------|-----------|-------------------------------------------------|
| `id`        | bigint    | not null, primary key                           |
| `author_id` | bigint    | not null, `foreign_key: {to_table: :users}`       |
| `channel_id` | bigint    | not null, foreign_key                           |
| `body`      | text      | not null (will allow null if media can be sent) |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* belongs to an `author`, a reference to a `user_id` key
* belongs to a `channel`

### `servers` ###
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `owner_id`  | bigint    | not null              |
| `title`     | string    | not null              |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |
* belongs to an `owner` (reference to key `user_id`)
* has many `memberships`
* has many `channels`

### `relationships` ###
| column name              | data type | details                                                                |
|--------------------------|-----------|------------------------------------------------------------------------|
| `id`                     | bigint    | not null, primary key                                                  |
| `sender_id` | bigint    | not null, `foreign_key: {to_table: :users}`, `unique: {scope: :target_id, :relationship_type}` |
| `receiver_id`              | bigint    | not null, `foreign_key: {to_table: :users}`                              |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* belongs to an `sender`, a reference to a `user_id` key
* belongs to a `receiver`, a reference to a `user_id` key
