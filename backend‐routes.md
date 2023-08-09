# Backend Routes #
## API Endpoints ##
### ` users ` ###
* `POST /api/users` - sign up
* `DELETE /api/users` - delete account
* `GET /api/users/:userId` - find a user to interact with them
* `PUT /api/users/:userId` - edit a user profile

### belongs to `users` ###
* `GET /api/users/:userId/blocked` - get a list of blocked users
* `GET /api/users/:userId/friends` - get a list of user's friends
* `GET /api/users/:userId/channels` - get the channels of a user
* `GET /api/users/:userId/messages` - get all messages sent by a user
* `GET /api/users/:userId/channels/messages` - get the messages in a specific channel of a user
* `GET /api/users/:userId/servers` -get the servers of a user

### ` session ` ###
* `GET /api/session` - restore session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### ` channels ` ###
* `POST /api/channels` - create a channel
* `DELETE /api/channels` - delete a channel
* `PUT /api/channels/:channelId` - edit a channel
* `GET /api/channels/:channelId/buckets` - get the buckets from a channel
* `GET /api/channels/:channelId/buckets/:bucketId` - get a specific bucket from a channel

### `messages` ###
* `POST /api/messages` - send a message
* `DELETE /api/messages` delete a message
* `PUT /api/messages/:messageId` - edit a message

### `buckets` ###
* `POST /api/buckets` - create a bucket
* `PUT /api/buckets/:bucketId` - update a bucket
* `DELETE /api/channels/:channelId/buckets` - delete a bucket

### `servers` ###
* `POST /api/servers` -create a server
* `DELETE /api/servers` - delete a server
* `PUT /api/servers/:serverId` - edit a server

### `memberships` ###
* `POST /api/memberships` - join a server or channel
* `DELETE /api/memberships` - leave a server or channel

### `relationships` ###
* `POST /api/relationships` - add a friend/block a user
* `DELETE /api/relationships` - remove a friend/unblock a user

