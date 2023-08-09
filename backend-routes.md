# Backend Routes #

## API Endpoints ##

### ` users ` ###
* ` POST /api/users ` - create a user
* ` DELETE /api/users/:userId ` - delete a user
* ` PATCH /api/users/:userID ` - update a user
* ` GET /api/users/:userId ` - gets a user's information

### ` memberships ` ###
* ` POST /api/memberships ` - become a member of a server or channel
* ` DELETE /api/memberships/:membershipId ` - leave a server or channel

### ` relationships ` ###
* ` POST /api/relationships/ ` - add a friend / block a user
* ` DELETE /api/relationships/:relationshipId ` - remove a friend / unblock a user

### ` servers ` ###
* `GET /api/servers/:serverId/ ` - get a server's information
* `PATCH /api/servers/:serverId ` - update a server
* `DELETE /api/servers/:serverId ` - delete a server

### ` channels ` ###
* `GET /api/channels/:channelId ` - get a channel's information

### ` buckets ` ###
* ` PATCH /api/buckets/:bucketId ` - update a bucket
* ` DELETE /api/buckets/:bucketId ` -delete a bucket

### ` messages ` ###
* ` PATCH /api/messages/:messageId ` - update a message
* ` DELETE /api/messages/:messageId ` - delete a message


