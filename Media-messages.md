You can record audio or video messages and send them to the user. If you try to call a person that is not online, you'll be offered to choose if you want to record and send the message. When a message (audio/video mp4 file) is uploaded to our server you will get either a link to the message or you can implement custom functionality for handling media message links.

### Get the message link
All you need to do to enable this feature is to specify a parameter in the config.

```javascript
tlr.init({  
 audio_video_messages: true
});
```

### Send the link with custom email implementation
If you want to implement custom functionality for handling the message link you need to listen to "mediamessageuploaded" and define additional parameters when executing tlr.performCall function.

```javascript
tlr.init({  
 audio_video_messages: true
});

tlr.on('mediamessageuploaded', (data) => {
// example of returned data object
// {
//   expiration_time: "2020-11-26T10:03:16.698Z"  
//   message_id: "ca8403f6158f2e5062e4bc5db17e0399e703766faca0f389105390abdcda244f"
//   message_link: "https://rtc.talaria.solutions/demo/message.html?message_id=ca8403f6158f2e5062e4bc5db17e0399e703766faca0f389105390abdcda244f"
//   message_type: "audio"
//   to: {
//     avatar: "https://rtc.talaria.solutions/uploads/elder/3225/avatar/medium_avatar.jpeg"
//     full_name: "John Doe"
//     id: "3225"
//     username: "e-3225-John Doe"
//     username_prefix: "e"
//     voicemailEmail: "johndoe@email.com"
//   }  
// }
  
  return new Promise((resolve, reject) => {
    sendWithCustomEmailService().then(() => {
      const custom_success_message = 'Email successfully sent!';
      resolve(custom_success_message);
    }).catch() => {
      reject(error);
    });
  });  
});

const username = 'e-3225-John Doe';
const voicemailEmail = 'johndoe@email.com';

tlr.performCall(username, voicemailEmail);
```
It's important that the callback function for 'mediamessageuploaded' event returns a promise and that you resolve that promise returning the custom message to be displayed when all processes are finished.

### Get the list of all media messages the user has recorded using built-in UI

```javascript
tlr.AVMessages.open();
```

### Get the list of all media messages using code only

```javascript
tlr.AVMessages.get().then(data => {
  // example of the data object:
  // created_at: "2021-01-26T10:24:14.000Z"
  // expiration_time: "2021-02-25T10:24:14.000Z"
  // last_accessed_at: null
  // message_id: "b110eba510dcb046626f525cda889d61d99ab56fbffce692b8afac0672ecfaea"
  // receipient_name: "Test User"
  // title: "Message title"
}).catch(error => console.log(error));
```

### Create new custom media message using UI dialog

```javascript tlr.createMediaMessage({
  screencast: true, // if you want to record screencast,
  full_name: 'John Doe', // required
  info_title: 'Create media message', // optional
  info_message 'Message under the info_title', // optional
  send_message_text: 'Upload Message', // this is text for button label
  success_message: 'You successfully created media message' // Success message after upload
});




