# Postgres Database Schema #

## `users` ##
* has many `messages`
* has many `friends`, a reference to a `user_id` key
* has many `channels` and `servers` `through: :memberships`

## `memberships` ##
* belongs to a `user`
* belongs to either a `channel` or `server`

## `channels` ##
* belongs to a `server` (optional)
* has many `memberships`
* has many `buckets`
* has many `messages` `through: :buckets`

## `buckets` ##
* belongs to a `channel`
* has many `messages`

## `messages` ##
* belongs to an `author`, a reference to a `user_id` key
* belongs to a `bucket`

## `servers` ##
* has many `memberships`
* has many `channels`

