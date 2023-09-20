``` javascript

{
    entities: {
        users: {
            userObjectId: UserObject
        },

        servers: {
            serverId: ServerObject
        },

        channels: {
            channelId: ChannelObject
        },

        messages: {
            messageId: MessageObject
        },

        friends: {
            friendId: FriendObject
        },

        incomingFriends: {
            incomingFriendId: FriendObject
        }
    },

    ui: {
        modalType: [false, 'userSettings', 'serverSettings', 'channelSettings', 'findConversation'],
        modalPage: 0,
        centerPanel: ['friends', 'channel'],
        centerPanelPage: 0,
        leftPanelChannelList: [true/false],
        selectedServer: 0,
        selectedChannel: 0
    },

    session: {
        errors: ['error string'],
        user: UserObject
    }
}

```