# Feature List #
Discord is an app that allows users to send instant messages directly to another user or in a channel with several users. Users can be invited to messaging channels or servers hosting several channels.

### 1) Hosting ###

### 2) User CRUD & Auth ###
 * Users can sign up, sign in, sign out
 * Users can use a demo account to try the site
 * Most features require user to be signed in

### 3) Server CRUD & Memberships ###
 * Users can create servers that can contain many channels
 * Users can invite other users to the server 
 * Users can change the name of a server

### 4) Channel CRUD ###
 * Users create messaging channels in servers.
 * Users can change the name of a channel

### 5) Messaging with WebSockets ###
 * Users can send messages that are stored and displayed through a channel
 * WebSocket broadcasts message to all users connected to the channel for instant transmission

### 6) User Search & Friendships ### 
 * Users can find other users
 * Found users can be added as a friend
 * Friends can be added to servers

### 7) BONUS FEATURE: File Attachments for Messages ###
 * Users can send images and other attachments with a message
 * Attached files are limited to a set size of 25MB

### 8) BONUS FEATURE: Live Calling ###
 * Users can use messaging channels to create a proxy-channel for live-calling
 * Users can set up dedicated calling channels in servers

### 9) Production README ###