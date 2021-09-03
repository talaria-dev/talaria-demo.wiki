You can record your screen and upload it to the rtc server. Once the upload is done you'll get a link to the recorded screencast.

### Initiate screencast

```javascript
tlr.recorder.createScreencast({
  title: 'Screencast Title'
});
```

### Create new custom screencast using UI dialogue

```javascript
tlr.createMediaMessage({
  screencast: true, // if you want to record screencast,
  title: 'My message to you', // message title, optional
  recipient_name: 'John Doe', // recipient name, optional
  info_title: 'Create media message', // UI dialogue title, optional
  info_message: 'Message under the info_title', //I dialogue explanation message, optional
  send_message_text: 'Upload Screencast', // this is text for the UI button label
  success_message: 'You have successfully created screencast' // Success message after upload
}, function(data){console.log(data)});
```
