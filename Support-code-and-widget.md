Support code is a 12-digit code that can be generated using Talaria API, and it can be passed via any communications means, including the phone call (think support agent in a call centre) to the person that can apply the code via the Talaria widget. Support code is a special kind of quick call link that lasts for 1 hour and can be conveniently passed verbally (as opposed to quick call links, which are 32-bit alphanumeric strings).

To generate a support code, you can call “quick_calling” on our REST API or use the tlr client API. Here is REST API example:

```javascript
$.get('/api/quick_calling/', {
  client_id: client_id,
  client_token: client_token,
  username: username,
  user_full_name: user_full_name,
  avatar: avatar,
  invited_person_name: invited_person_name,
  room_name: tlr.config.room_name,
  twelve_digit_code: "true"
}, (data, status, xhr) => {
  console.log(data);
  if (data.error) {
    console.log('Error: ' + data.error);
  } else {
    console.log('Here is support code: ' + data.data.quick_call_token);
  }
});
```

Here is an example using the tlr client API:

```javascript
 tlr.support_code.createSupportCode(optional_person_name).then(function(data){  
      var code = data.quick_call_token;
      
 }).catch(error => {console.log(error)});
```

You can create a landing page for quick call links on your server in order to fully customize the user experience to match your brand. You can get started by copying the “calling.html” page from our demo to your server. See the page [here](https://github.com/talaria-dev/talaria-demo/blob/master/demo/calling.html).

### Get the list of all support codes (and quick call links) that the user has created using built-in UI

```javascript
tlr.quickLinks.open();
```

### Get quick call links using code only
```javascript
tlr.quickLinks.get().then(data => {
  // example of the data object
  // expiration_time: "2021-01-22T22:38:40.000Z"
  // invited_person_name: "Zweischen"
  // last_used_at: "2021-01-21T23:34:35.000Z"
  // room: ""
  // token: "aaf499a69391b2c9763c7956f1472da069f5802febd453ae401209cdfdd56908"
}).catch(error => console.log(error));
```