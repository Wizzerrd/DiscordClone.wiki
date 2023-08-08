# Frontend Routes #

### Initial Routes ###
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
* `/channels/:channelId`
  * `Channel`
* `/channels/:channelId/edit`
  * `ChannelForm`
* `/channels`
  * `SearchForm`

### Server Routes ###
* `/servers/:serverId`
  * `Server`
* `/servers/:serverId/edit`
  * `ServerForm`
* `/servers/:serverId/:channelId`
  * `Channel`
* `/servers/:serverId/:channelId/edit`
  * `ChannelForm`
* `/servers`
  * `SearchForm`