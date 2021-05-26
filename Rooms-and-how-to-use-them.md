In the Talaria RTC implementation, being in the room is necessary to be able to initiate and receive calls, as well as to know the presence status (online/offline) of peers. By default, if the room is not specified using room_name config param, users joining the default room - named after client_id param value. If room_name is specified, the user will join room named like <client_id>-<room_name>. Here are examples:

```javascript
tlr.configure({
user: {
  id: '0001',
  full_name: 'Jon Doe'
},
credentials: {
  client_id: 'acme',
  client_token: '3464374557457457854'
}});
```

After connecting, the user will join room 'acme'.

```javascript
tlr.configure({
  user: {
    id: '0001',
    full_name: 'Jon Doe'
  },
  credentials: {
    client_id: 'acme',
    client_token: '3464374557457457854'
  },
  room_name: 'myroom1'
});
```
After connecting, the user will join room 'acme-myroom1'.

Users connected to the Talaria RTC server can only call and receive calls from users that are in the same room. Also, “onlinepresencechanged” event is only triggered for the users in the same room.

Rooms can be used to separate your users into different groups for security/privacy reasons. As an example, if you are integrating Talaria in your product, and you have your end-users that belong to different companies (your clients) you can safely separate them using rooms to preserve their privacy.

