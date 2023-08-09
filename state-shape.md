# State Shape #
``` javascript
{
    state: {

        entities: {

            users: [UserObject],

            memberships: [MembershipObject],

            relationships: [RelationshipObject],

            servers: [ServerObject],

            channels: [ChannelObject],

            buckets: [BucketObject],

            messages: [MessageObject]

        },
    
        ui: {

            modal: [false, 'userSettings', 'serverSettings', 'channelSettings', 'findConversation'],

            loading: [true/false],

            centerPanel: ['friends', 'channel'],

            leftPanelChannelList: [true/false],

            rightPanel: [true/false],

        },
    
        session: {

            sessionToken: 'string',

            user: userId

        },
    
        errors: {

            login: ["Login or password is invalid."],

            createUser: ["Username can't be blank"],

            createServer: ["Server name can't be blank"]
            
        }

    }
}

```