With Talaria you can call regular phone numbers, both landlines and cell phones, all over the world. 

Be sure to connect to the rtc server before you try to call or perform the configure method passing the credentials and the user object.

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

And then

```javascript
tlr.phoneCall.open();
```