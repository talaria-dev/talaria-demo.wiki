Quick call links can be used by your user to get on the call with people outside of their organizations without requiring those people to register the accounts or enter passwords. Once generated, quick call links are valid for 24 hours. After 24 hours the link (and associated quick call token) expires and cannot be used.

To generate a quick call link, you can call use “quick_calling” on our API and pass client_id, client_token, username,  user_full_name, invited_person_name, and optional avatar and room. username and  user_full_name are of the person that invites- current user. 

Here is an example suing REST API:

```javascript
$.get('/api/quick_calling/', {
  client_id: client_id,
  client_token: client_token,
  username: username,
  user_full_name: user_full_name,
  avatar: avatar,
  invited_person_name: invited_person_name,
  room: tlr.config.room_name
}, (data, status, xhr) => {
  console.log(data);
  if (data.error) {
    console.log('Error: ' + data.error);
  } else {
    const localtime = new Date(data.data.expiration_time).toString().split(' GMT')[0];
    console.log('Here is quick call link on SeeYouLink rtc3 server: ' + data.data.quick_call_link);
    console.log('Here is quick call token that you can use to create quick call link pointing to the page on your server: ' + data.data.quick_call_token);
    console.log('It will expire at ' + localtime + '.');
  }
});
```

Here is an example suing REST API:

```javascript
 tlr.quickLinks.createLink(name).then(function(data){  
      var link_url = data.quick_call_link;
      var link ='<a href="'+link_url+'" target="_blank">Click here to call support agent!</a>'
      navigator.clipboard.writeText(link).then(function() {
        tlr.notify({
          icon: 'refresh',
          icon_color: 'green',
          message: 'Quick Call Link Copied to Clipboard!',
          autohide: true
        });
      }, function() {
        console.log('error copying quick call link!');
      });
    
    }).catch(error => {console.log(error)});
'''

You can create a landing page for quick call links on your server in order to fully customize the user experience to match your brand. You can get started by copying the “calling.html” page from our demo to your server.

### Get quick links using built-in UI

```javascript
tlr.quickLinks.open();
```

### Get quick links using code only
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