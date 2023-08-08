# Frontend Routes #

### Misc Important Routes ###
* `/`
  * `Splash`
* `/login`
  * `UserForm`
* `/signup`
  * `UserForm`

### User Lookup Routes ###
* `/users`
  * `SearchForm`
* `/users/:userId`
  * `UserProfile`

### Profile Routes ###
* `/profile`
  * `UserProfile`
* `/profile/edit`
  * `UserForm`

### Channel Routes ###
* `/:channelId`
  * `Channel`
* `/:channelId/edit`
  * `ChannelForm`

### Server Routes ###
* `/:serverId`
  * `Server`
* `/:serverId/edit`
  * `ServerForm`
* `/:serverId/:channelId`
  * `Channel`
* `/:serverId/:channelId/edit`
  * `ChannelForm`