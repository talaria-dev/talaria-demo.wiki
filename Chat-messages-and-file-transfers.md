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

```chat_message_setter``` - A promise that will resolve once the message has been saved to the server. Used when storing conversations on the client's server. (default is ```null```)

```javascript
function saveChatMessage(message){  
  return new Promise(function(resolve){  
    $.post( "/api/save_chat_message/", message, function() {      
      resolve();
    });
  });
}
// tlr.config
// ...
{
chat_message_setter: saveChatMessages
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


