Talaria conference rooms support up to 50 persons in the conference call. While these are theoretical limitations, it is important to understand that practical limitations, in most cases, are nearer to 30 people, because of bandwidth and hardware limitations of involved participants.

You can create a conference room and get an access link that you can share with others. Access is secured by URL with token and a password is not required to join. 

### Create conference room using UI
Please note that you need to be connected to the server or to perform configure before you start to create conference room. 
```javascript
tlr.configure({
  credentials: {
    client_id: '',
    client_token: ''
  },
  user: {
    id: '123',
    full_name: 'Jon Doe'    
  }
});
```

And then to open UI dialogue

```javascript
tlr.confRoom.open();
```

### Create a conference room using code only

```javascript
tlr.confRoom.create({
  client_id: '...',
  client_token: '...',
  user: {
    id: '123',
    full_name: 'Jon Doe'
  },
  room_title: 'Test Room',
  mode: 'Collaboration | Presentation | Grid',
  accessible_from: Date Object,
  accessible_to: Date Object
});
```

### Get conference rooms list using built-in UI
```javascript
tlr.confRoom.openList();
```

### Get conference rooms list using code only

```javascript
tlr.confRoom.getList().then((data) => {
  // example of the data object
  // accessible_from: "2021-01-26T10:03:10.000Z"
  // accessible_to: "2021-01-27T10:03:10.000Z"
  // created_at: "2021-01-26T10:03:10.000Z"
  // mode: "collaboration"
  // room_id_token: "c590d2bfbe26ba5a4c549b87146a22da79e22bc79b9c42e17229d3340dd3bc69"
  // title: "Test conference room"
}).catch(error => console.log(error));
```
### Join the conference room using code only

```javascript
tlr.confRoom.join(roomIdToken);
```