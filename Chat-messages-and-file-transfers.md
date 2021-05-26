During the call, the chat window can be open, and text messages and files can be exchanged.

### Open chat via code

```javascript
tlr.chat.open(['demo-1234-John Doe', 'demo-5678-Jane Doe']);
```
```open``` method accepts an array of conversation participant's usernames as strings as the first argument, and onClose promise as the second argument.

### Chat options

```preserve_chat_conversations_in_local_storage``` - Used to preserve conversations in browser's local storage. (default is ```true```)

```chat_message_getter``` - A promise that will return messages for the given array of participants. Used when storing conversations on the client's server. (default is ```null```)

```javascript
function getChatMessages(participants){  
  return new Promise(function(resolve){  
    $.get( "/api/get_chat_messages/", participants, function(messages) {      
      resolve(messages);
    });
  });
}
// tlr.config
// ...
{
chat_message_getter: getChatMessages
}
```

If you set the second option (```chat_message_getter```), the first one will be ignored.

### Clear chat conversations in local storage
That is recommended to be performed when a user is logged off from your application or website.

```javascript
tlr.chat.clearLocalStorage();
```

### Close chat conversation
``` javascript
tlr.chat.close();
```

### Events

See the [Events](https://github.com/seeyoulink/sylrtc-demo/wiki/Events#chatmessage) section in the documentation.

### Save chat messages to a self-hosted database

You can use ```tlr.on('chatmessage');``` to get a message received from another participant and store it in the database via your own method. See the example below.

```javascript
tlr.on('chatmessage', (message) => {
  /*
  // returned message object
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

  saveMessageInDatabase(message);
});
```
