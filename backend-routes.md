# Backend Routes #

## API Endpoints ##

### ` users ` ###
* ` POST /api/users ` - create a user
* ` PATCH /api/users/:user_id ` - update a user
* ` GET /api/users/:user_id ` - gets a user's information

### ` session ` ###
* ` GET /api/session ` - view logged-in user information
* ` POST /api/session ` - log in a user
* ` DELETE /api/session ` - log out a user

### ` memberships ` ###
* ` POST /api/memberships ` - become a member of a server or channel
* ` DELETE /api/memberships?user_id=:user_id&server_id=:server_id ` - leave a server

### ` friendships ` ###
* ` POST /api/friendships/ ` - add a friend
* ` DELETE /api/friendships?sender_id=:sender_id&receiver_id=:receiver_id ` - remove a friend 

### ` servers ` ###
* `GET /api/servers/:server_id/ ` - get a server's information (if invited)
* `POST /api/servers ` - create a server
* `PATCH /api/servers/:server_id ` - update a server
* `DELETE /api/servers/:server_id ` - delete a server

### ` channels ` ###
* `GET /api/channels/:channel_id ` - get a channel's information (if invited)
* `POST /api/channels ` - create a channel
* `PATCH /api/channels/:channel_id ` - update a channel
* `DELETE /api/channels/:channel_id ` - delete a channel

### ` messages ` ###
* ` POST /api/messages ` - send a message
* ` DELETE /api/messages/:message_id ` - delete a message

## HTML ##
* ` GET / ` - ` StaticPagesController#FrontendIndex `

