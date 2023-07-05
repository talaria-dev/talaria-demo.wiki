Configuration of the Talaria client can be done using the configure method, or by passing the configuration object to the init method during the initialization. The minimal configuration necessary to be able to connect is specifying the user and credentials.

### Displaying current configuration

To show the current configuration, you can use the config method.

```javascript
tlr.config();
```

### Configuration options

#### rtc_server

Specifies to which RTC server to connect. The default is the Talaria RTC server (https://rtc.talaria.solutions). In most cases, you should not change this.
```javascript
tlr.configure({
  rtc_server: 'myrtcserver.mydomain.com'
});
```

#### language
Sets the language for the user interface. The default is English (‘en’). Currently, available options are English, Norwegian ('no') and Serbian Latin (‘sr_Latn’).

```javascript
tlr.configure({language:'sr_Latn'});
```

#### i18n
Sets the copy for the user interface. It can be used to override specific default strings or add the complete translation of UI in a new language. A list of all strings can be seen here: [https://github.com/talaria-dev/talaria-demo/blob/master/demo/en.js](https://github.com/talaria-dev/talaria-demo/blob/master/demo/en.js)

```javascript
tlr.configure({i18n:
{message_uploaded: "Your message is ready, here is the message link that you can send to the message recipient.",
processing_message: "Processing your message, please wait..."}
});
```

#### enable_file_transfer
Whether or not to enable file transfer between the peers. Read more here.
```javascript
tlr.configure({enable_file_transfer: false});
```

#### avatar_path

This is used to specify to the tlr client how to map users to their avatars. You can pass the string value or function. The default value is ```null```, and in that case out fallback "user silhouette" image will be shown instead of the user's avatar.

##### String example

You can set the absolute or relative path to the avatars on your system using any of the user object params, e.g. id.
 
```javascript
tlr.configure({
  avatar_path: 'https://yourdomain.com/avatars/{id}.jpg'
});
```

##### Function example

```javascript
tlr.configure({
  avatar_path: function(user){
   // user = {
   //   id: '1234',
   //   full_name: 'John Doe',
   //   username_prefix: 'abc'
   // }
   return 'https://yourdomain.com/avatars/'+ user.id +'.jpg';
   // or return default image if user doesn't have avatar.
   return 'https://yourdomain.com/default_avatar_image.jpg';
});
```

#### room_name
Set the name of the room to join. By default, if room_name is not specified, all the users connecting with some client_id, e.g. “acme” are placed into the room “acme”. If you specify room_name “myroom”, and use the aforementioned client_id, your user will join the room “acme-myroom”. See “Rooms and how to use them” below for more info.
```javascript
tlr.configure({
  room_name: 'myroom'
});
```


#### ui_mode
Sets the mode of the user interface to “fullscreen” or unobtrusive “minimal” mode. The minimal mode is the default.
```javascript
tlr.configure({
  ui_mode: 'fullscreen'
});
``` 

#### ui_size
Sets the UI elements size. Value can be normal (default) or large.
```javascript
tlr.configure({
  ui_size: 'large'
});
```

#### show_buttons_label
Specifies whether to show labels of the buttons in the interface. The default is false.
```javascript
tlr.configure({
  show_buttons_label: true
});
```

#### start_call_with_cam
Configure whether the call should start with video and audio, or audio-only (video can be enabled after the call is established). Default is “true”.
```javascript
tlr.configure({
  start_call_with_cam: false
});
```


#### user
This is a required parameter, consisting of three sub-params.
```javascript
tlr.configure({
  user: {
    username_prefix: username_prefix,
    id: user_id,
    full_name: full_name,
    email: email
  }
});
```
username_prefix is an optional parameter, and you can use it to separate your users into groups. 
id (required) should be a unique id on the calling system of the given user. Suggested is to set it to user id on your system.
full_name (required) is a user's full name (first and last name) and it is used to display incoming caller names without requiring us to maintain a contact list or to do additional requests.
Param email is optional, and if provided will be used for notification about conference recordings- notify the user when the recording is available.

#### credentials
credentials is required param. See more above, under “Authentication”. 

Setting credentials using client_token:
```javascript
tlr.configure({
  credentials: {
    client_id: client_id,
    client_token: client_token
  }
});
```

Setting credentials using auth_token:
```javascript
tlr.configure({
  credentials: {
    client_id: client_id,
    auth_token: auth_token
  }
});
```

Setting credentials using quick_call_token:
```javascript
tlr.configure({
  credentials: {
    client_id: client_id,
    quick_call_token: quick_call_token
  }
});
```

#### single_incoming_call_only

The default is false. If set to true, it would prevent accepting incoming calls when the user is already in another call (which would create a conference, see “Conference calls” below). In that case, the caller will get rejected by the “User busy” message. This setting is only activated if a contact list is passed to the talaria client.

```javascript
tlr.configure({single_incoming_call_only: true});
```

#### audio
You can use this param to override default sounds for incoming and outgoing calls and hangups. An absolute path (full URL) to mp3 or wav file is necessary. Also, to avoid mixed content security warning, it should be served via https connection.

```javascript
tlr.configure({
  audio: {
    incoming: 'https://mydomain.com/incoming.mp3',
    outgoing: 'https://mydomain.com/outgoing.mp3',
    hangup: 'https://mydomain.com/hangup.mp3'
  }
});
```

#### default_notifications
This param is controlling the weather to show default notifications for missed calls, user busyness, and other events. Set it to false if you want to custom-handle those events.
```javascript
tlr.configure({
  default_notifications: false
});
```

#### preserve_chat_conversations_in_local_storage
This option is to store chat conversations in the browser's local storage. (default is true)

#### chat_message_getter
A promise that will return messages for the given array of participants. Used when storing conversations on the client's server. (default is ```null```)

#### contacts
You can pass contacts to the configuration object by adding array of user objects
```javascript
tlr.configure({
  contacts: [{
    username_prefix: username_prefix,
    id: user_id,
    full_name: full_name
  },
  //...
  ]
});
```

#### call_continuity_timeout
You can specify how long, in seconds, should we try to re-connect the call in the case of interruption before giving up (hanging up). Default is 15 seconds.

```javascript
tlr.configure({
  call_continuity_timeout: 25
});
```

#### enable_cobrowsing_continuity

Whether to enable automatic re-connection of co-browsing session in the case of interruption. It is disabled by default, and if enabled, fields masking on the page by the user will be disabled.

```javascript
tlr.configure({
  enable_cobrowsing_continuity: false
});
```

#### cobrowsing_continuity_timeout

You can specify how long, in seconds, should we try to re-connect the co-browsing session in the case of interruption before giving up. The default is 15 seconds

```javascript
tlr.configure({
  cobrowsing_continuity_timeout: 25
});
```

#### presence_colors

You can specify custom presence colors for presence states

```javascript
tlr.configure({
  presence_colors: {
    dnd: '#FB6C6C',
    away: '#ffaa00',
    chat: '#40ca71',
    xa: '#ddd'
  }
});
```

#### call_ring_timeout

It's the interval in seconds before the outgoing call is dropped. The default value is 60 seconds. Must be an integer.

```javascript
tlr.configure({
  call_ring_timeout: 30
});
```

#### call_to_room_transition

Whether to enable or disable seamless transition from P2P call into the conference room when more that 4 persons are in the call. Also, when it's enabled, an additional button is shown in the call toolbar for manual switching to the conference room. This is enabled by default.

```javascript
tlr.configure({
  call_to_room_transition: false
});
```



