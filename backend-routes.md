# Backend Routes #

## API Endpoints ##

### ` users ` ###
* ` POST /api/users ` - create a user
* ` DELETE /api/users/:userId ` - delete a user
* ` PATCH /api/users/:userID ` - update a user
* ` GET /api/users/:userId/friends ` - display a user's friends
* ` GET /api/users/:userId/blocked ` - displays a user's blocked users
* `GET /api/users/:userId/messages ` - get all messages sent by a user
* `GET /api/users/:userId/memberships ` - get all the memberships to channels and servers a user has

### ` messages ` ###
* ` PATCH /api/messages/:messageId ` - update a message
* ` DELETE /api/messages/:messageId ` - delete a message

### ` channels ` ###
* `GET /api/channels/:channelId/messages ` - get all messages sent in a channel
* `GET /api/channels/:channelId/buckets ` - get all buckets from a channel

### ` buckets ` ###
* ` GET /api/buckets/bucketId/messages ` - get all messages from a bucket
* ` PATCH /api/buckets/:bucketId ` - update a bucket
* ` DELETE /api/buckets/:bucketId ` -delete a bucket

### ` servers ` ###
* `GET /api/servers/:serverId/channels ` - get all channels in a server
* `GET /api/servers/:serverId/users ` - get all users in a server
* `PATCH /api/servers/:serverId ` - update a server
* `DELETE /api/servers/:serverId ` - delete a server

### ` memberships ` ###
* ` POST /api/memberships ` - become a member of a server or channel
* ` DELETE /api/memberships/:membershipId ` - leave a server or channel

### ` relationships ` ###
* ` POST /api/relationships/ ` - add a friend / block a user
* ` DELETE /api/relationships/:relationshipId ` - remove a friend / unblock a user