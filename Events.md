#### onlinepresencechanged

onlinepresencechanged event is triggered whenever some user enters (come online) or leaves the room (offline). It returns an array of all online users in the room.

```html
<div data-username="rs-1234-Jim Doe" class="contact online">Call Jim Doe</div>
<div data-username="rs-5678-Jane Doe" class="contact online">Call Jane Doe</div>
```

```javascript
tlr.on('onlinepresencechanged', (onlineUsers) => {  
  // onlineUsers is an array of users that are currently online, e.g.
  [{
    avatar: '',
    full_name: "John Doe",
    id: "1234",
    presence: {
      code: "dnd",
      color: "#FB6C6C",
      state: "Do not disturb",
      status: "On meeting...",
    },
    room_join_time: 1630315369485,
    rtcid: "D3pwiRQ50VRSV7gG",
    username: "-1234-John Doe"
  }]  

  $('.contact').each(function(i, contact){
    const online = $.grep(onlineUsers, function(user){
      return user.username == $(contact).attr('data-username');
    })[0];

    if (online) {
      $(contact).toggleClass('online', true);
    } else {
      $(contact).toggleClass('online', false);
    }
  });  
});
```

#### incomingcall
incomingcall event is fired when the user receives an incoming call. It passes along the caller user object.

```javascript
tlr.on('incomingcall', (caller) => {
  /*
  // caller object is returned:
  {
    prefix: 'rs', 
    id: '1234',
    full_name: 'John Doe',
    avatar: '/_UserUploads/ProfileImg/1234'
  }
  */
});
```

#### outgoingcall
outgoingcall event is fired when the user initiates the call to some other user. It passes along the user object of the user that is being called.

```javascript
tlr.on('outgoingcall',(target_user) => {
  /*
  // target_user object is returned:
  {
    prefix: 'rs', 
    id: '1234',
    full_name: 'John Doe',
    avatar: '/_UserUploads/ProfileImg/1234'
  }
  */
});
```

#### callstarted
callstarted event is fired when the call is established. It passes along the user object of the user with whom the call is established.

```javascript
tlr.on('callstarted', (correspondent) => {
  /*
  // correspondent user object is returned:
  {
    prefix: 'rs', 
    id: '1234',
    full_name: 'John Doe',
    avatar: '/_UserUploads/ProfileImg/1234'
  }
  */
});
```

#### callcompleted
callcompleted event is fired when the call finished. It passes along the object with the information about the call.
```javascript
tlr.on('callcompleted', (call) => {
  /*
  // call object is returned:
  { user: {
    prefix: 'rs', 
    id: '1234',
    full_name: 'John Doe',
    avatar: '/_UserUploads/ProfileImg/1234'
  },
    duration: 67, // call duration in seconds
    messages: 2 // number of messages exchanged in chat while in the call
  }
  */ 
});
```

#### missedcall
missedcall event is fired when the user missed the call. It passes along the object with the information about the missed call.
```javascript
tlr.on('missedcall', (missed_call) => {
  /*
  // missed_call object is returned:
  { user: {
    prefix: 'rs', 
    id: '1234',
    full_name: 'John Doe',
    avatar: '/_UserUploads/ProfileImg/1234'
  },
  time: '23:14', // time of the missed call in users local time, 24h format
  }
  */
});
```

#### callrejected
callrejected event is fired when the call that the user initiate is rejected. It passes along the object with the information about the rejected call.
```javascript
tlr.on('callrejected', (rejected_call) => {
  /*
  // rejected_call object is returned:
  { user: {
    prefix: 'rs', 
    id: '1234',
    full_name: 'John Doe',
    avatar: '/_UserUploads/ProfileImg/1234'
  },
  reason: 'user_busy'
  }
  */
});
```
Possible values of the reason field are:
user_busy - target user has rejected call by clicking hangup
contacts_only - target user only accepts calls from his contacts and user calling is not in contact list (see accept_calls_from_contacts_only param )
single_incoming_call - target user is in single incoming call mode (see single_incoming_call_only param )
call_full - target user is already in the conference call with 4 participants and no further callers can be added

#### message
message event is fired when new P2P (other online user in the same room) message is received.

```javascript
tlr.on('message', (message) => {
  /*
  // example message object:
  data: "test",
  user: {
    avatar: "https://staging.seeyoulink.com/uploads/elder/2039/avatar/medium_avatar.jpeg",
    full_name: "Zoran Curcin",
    id: "2039",
    username: "e-2039-Zoran Curcin",
    username_prefix: "e"
  }
  */
});
```
Message object consists of data (can be string, array, or object) and the user object - sender of the message.

#### chatmessage

The event is fired every time you receive a chat message.

```javascript
tlr.on('chatmessage', (message) => {
  /*
  // example data object:
  created_at: '2021-03-17T10:42:04.585Z'
  created_by: 'demo-1234-John Doe'
  participants: ['demo-1234-John', 'demo-5678-Jane', 'demo-9101-Jim']
  text: "hallo" // will be present if it's text message
  file: { // will be present if it's file transfer 
    name: 'podcast_12.mp3'
    type: 'audio/mpeg'
    size: '133.81' // MB
  }
  */
});
```

#### popupopened

The event is fired every time Talaria is connected in a new popup window. See [here](https://github.com/talaria-dev/talaria-demo/wiki/Popup-window) about the popup windows.

```javascript
tlr.on('popupopened', () => {
  /*
  do something here
  */
});
```

#### popupclosed

The event is fired every time Talaria connected popup window is closed. See [here](https://github.com/talaria-dev/talaria-demo/wiki/Popup-window) about the popup windows.

```javascript
tlr.on('popupclosed', () => {
  /*
  do something here
  */
});
```

#### contactadded

This event is fired when contact is added externally. If you add contact in your main window this will be fired in the popup window if is open and vice versa.

```javascript
tlr.on('contactadded', () => {
  /*
  do something here
  */
});
```

#### contactremoved

This event is fired when contact is removed externally. If you remove contact in your main window this will be fired in the popup window if is open and vice versa.

```javascript
tlr.on('contactremoved', () => {
  /*
  do something here
  */
});
```
#### confroomjoined

This event is fired when the user joined the conference room and it will return roomIdToken.

```javascript
tlr.on('confroomjoined', (roomIdToken) => {
  /*
  do something here
  */
});
```
#### confroomleft

This event is fired when the user leaves the conference room and it will return roomIdToken.

```javascript
tlr.on('confroomleft', (roomIdToken) => {
  /*
  do something here
  */
});
```