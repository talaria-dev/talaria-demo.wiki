To connect to the server, you use the connect method. You need to set the minimal required configuration options prior to connecting (user and credentials params). You can do that using the configure method before connect, or by passing the configuration params to the init method. Once established, the connection will be kept alive and reconnect automatically in case of network disconnections and such until you disconnect by issuing disconnect command.

```javascript
tlr.configure({
  user: {
  id: '0001',
  full_name: 'Jon Doe'
},
credentials: {
  client_id: 'acme',
  client_token: '3464374557457457854'
 }
});

tlr.connect().then((rtcId) => {
  console.log('You are connected to the RTC server!');
  console.log('Your rtc id is:', res);
 }).catch((errCode) => {
  console.log('Connection to RTC server failed!');
  console.log(errCode);
 });
```

To disconnect:
```javascript
tlr.disconnect();
```

