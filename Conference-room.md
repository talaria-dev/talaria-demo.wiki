You can create a conference room and get an access link that you can share with others. There are two options.

### Create conference room using UI
Please note that you need to be connected to the server or to perform configure before you start to create conference room. 
```javascript
sylrtc.configure({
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

And then to open UI dialog

```javascript
sylrtc.confRoom.open();
```

### Create a conference room using code only

```javascript
sylrtc.confRoom.create({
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
sylrtc.confRoom.openList();
```

### Get conference rooms list using code only

```javascript
sylrtc.confRoom.getList().then((data) => {
  // example of the data object
  // accessible_from: "2021-01-26T10:03:10.000Z"
  // accessible_to: "2021-01-27T10:03:10.000Z"
  // created_at: "2021-01-26T10:03:10.000Z"
  // mode: "collaboration"
  // room_id_token: "c590d2bfbe26ba5a4c549b87146a22da79e22bc79b9c42e17229d3340dd3bc69"
  // title: "Test conference room"
}).catch(error => console.log(error));
```