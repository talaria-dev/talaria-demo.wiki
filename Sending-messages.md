Using the sendMessage method and message event listener, messages can be exchanged between users.

```javascript
tlr.sendMessage({
  data: 'test', // data can be string, array or object
  username: 'e-2039-Zoran Curcin1' // recipient of the message
}).then(() => console.log('success')).catch((error) => console.log(error));
// example of the error object
// { code: "invalid_username", text: "user is not online or username is not valid" }
```