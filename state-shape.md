# State Shape #
``` javascript
{
    state: {

        entities: {
    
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

            user: UserObject
            
        },
    
        errors: {
    
        }

    }
}
```