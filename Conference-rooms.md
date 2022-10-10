Talaria conference rooms support up to 50 persons in the conference call. While these are theoretical limitations, it is important to understand that practical limitations, in most cases, are nearer to 30 people, because of bandwidth and hardware limitations of involved participants.

You can create a conference room and get an access link that you can share with others. Access is secured by URL with token and a password is not required to join. 

### Create a conference room using UI
Please note that you need to be connected to the server or to perform configuration before you start to create the conference room. 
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
  email: 'example@mail.com', // for sending recordings links
  room_name: 'Test Room',
  mode: 'Collaboration | Presentation | Grid',
  availability: 'next_24_hours | next_7_days | unlimited | custom',
  accessible_from: Date Object, // required only if 'availability' is set to 'custom'
  accessible_to: Date Object // required only if 'availability' is set to 'custom'
}).then((data) => {console.log(data)});
```

### Understanding conference room modes

The mode parameter controls the behavior of the algorithm that determines how much bandwidth is allocated to each track (video stream) in the conference.

Grid mode should be used in use cases where all subscribed video tracks are equally important. When this mode is used, the available bandwidth is split uniformly among all the tracks independently of their priorities. 

Collaboration mode is for applications where some video tracks are more important than others, but we still want to keep the rest of the video tracks visible, for example, in videoconferencing meetings having the typical UI layout where the dominant speaker is rendered in the central area, and the rest of participants are rendered as thumbnails in a bottom row. When a participant is configured to use collaboration mode, the available bandwidth is split in proportion to the render area (i.e. video dimensions) assigned to each track.  That means that the dominant speaker has most of the bandwidth assigned.

Presentation mode is for use-cases where some video tracks are critical for the end-user experience and must be preserved at any cost, for example, in webinars where a speaker shares some kind of presentation to an audience of viewers. In this case, viewers' webcams should rather be switched-off if the webinar screen share quality is at risk.
When a participant is configured to use presentation mode, higher priority tracks will be assigned all the bandwidth they require so that only when all the tracks of a given priority are at their maximum, the lower priority ones will be allocated.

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

### Delete conference room using built-in UI

```javascript
tlr.confRoom.openList();
```
When the dialogue opens, click on the red trash can icon next to the room name.

### Delete conference room using code only

```javascript
tlr.confRoom.remove(roomIdToken).then().catch(error => console.log(error));
```

### Join the conference room using code only

```javascript
tlr.confRoom.join(roomIdToken);
```

### Recording conferences

Any conference participant can initiate conference recording. To start recording, open the menu at the bottom of the screen by clicking on "More" and then "Start Recording". The message "Recording has started" will appear in the top right corner of the screen. To stop the recording, open the "More" menu and click "Stop Recording". Upon stopping the recording, a message will appear explaining that the recording will be processed once all participants leave the room. It will also inform who will receive the recording link via notification or email. Please understand:

1. If all participants leave the room with the recording started but nobody has stopped recording, the recording will be lost.
2. If the user who created the room has an email parameter provided with the user object, the recording link will be sent to that email address.
3. If the user who created the room doesn't have an email parameter provided with the user object, the recording link will be sent as a talaria notification to that user IF USER HAPPENS TO BE ONLINE AT THE MOMENT WHEN RECORDING IS FINISHED PROCESSING AND IS AVAILABLE.

### Seeing a list of recordings using built-in UI

```javascript
tlr.confRoom.openRecordings();
```

### Seeing a list of recordings using code only

```javascript
tlr.confRoom.getRecordings().then((data) => {
  console.log(data)
}).catch(error => console.log(error));
```

### Delete conference room recordings using built-in UI

```javascript
tlr.confRoom.openRecordings();
```
When the dialogue opens, click on the red trash can icon next to the recording.




