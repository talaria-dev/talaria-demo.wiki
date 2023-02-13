Quick call links can be used by your user to get on the call with people outside of their organizations without requiring those people to register the accounts or enter passwords. Once generated, quick call links are valid for 24 hours. After 24 hours the link (and associated quick call token) expires and cannot be used.

To generate a quick call link, you can call use “quick_calling” on our REST API or use the tlr client API. Here is REST API example:

```javascript
$.get('/api/quick_calling/', {
  client_id: client_id,
  client_token: client_token,
  username: username,
  user_full_name: user_full_name,
  avatar: avatar,
  invited_person_name: invited_person_name,
  room_name: tlr.config.room_name
}, (data, status, xhr) => {
  console.log(data);
  if (data.error) {
    console.log('Error: ' + data.error);
  } else {
    const localtime = new Date(data.data.expiration_time).toString().split(' GMT')[0];
    console.log('Here is quick call link: ' + data.data.quick_call_link);
    console.log('Here is quick call token that you can use to create quick call link pointing to the page on your server: ' + data.data.quick_call_token);
    console.log('It will expire at ' + localtime + '.');
  }
});
```

Here is an example using tlr client API:

```javascript
 tlr.quickLinks.createLink(invited_person_name).then(function(data){  
      var link_url = data.quick_call_link;
      
 }).catch(error => {console.log(error)});
```

You can create a landing page for quick call links on your server in order to fully customize the user experience to match your brand. You can get started by copying the “calling.html” page from our demo to your server. See the page [here](https://github.com/talaria-dev/talaria-demo/blob/master/demo/calling.html).

### Generating 12-digit codes as quick call tokens

[To see more about 12-digit support codes, click here](https://github.com/talaria-dev/talaria-demo/wiki/Support-code-and-widget)

You can pass the "twelve_digit_code" param with the value "true" to generate a simple token that consists of 12 digits instead of a 32-bit complex token. Twelve digits tokens are limited to 1 hour validity period and are meant for convenience when code needs to be given, e.g. via a phone call.

```javascript
$.get('/api/quick_calling/', {
  client_id: client_id,
  client_token: client_token,
  twelve_digit_code: "true",
  username: username,
  user_full_name: user_full_name,
  avatar: avatar,
  invited_person_name: invited_person_name,
  room_name: tlr.config.room_name
}, (data, status, xhr) => {
  console.log(data);
  if (data.error) {
    console.log('Error: ' + data.error);
  } else {
    const localtime = new Date(data.data.expiration_time).toString().split(' GMT')[0];
    console.log('Here is quick call token that you can use to create quick call link pointing to the page on your server: ' + data.data.quick_call_token);
    console.log('It will expire at ' + localtime + '.');
  }
});
```

### Get the list of all quick call links that the user has created using built-in UI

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