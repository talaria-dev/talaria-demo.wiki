You can send an SMS message to any phone number. Be sure to connect to the rtc server before you try to call or perform the configure method passing the credentials and the user object. You can choose to open the UI dialog or do it from code.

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

And then to open UI dialog

```javascript
tlr.sms.open();
```

or via code

```javascript
tlr.sms.send('phone_number', 'message').then(() => {
  // do something on success
}).catch(error => {
  // handle error
});
```