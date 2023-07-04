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
 tlr.supportCode.createSupportCode(optional_person_name).then(function(data){  
      var code = data.quick_call_token;
      
 }).catch(error => {console.log(error)});
```

### Get the list of all support codes (and quick call links) that the user has created using built-in UI

```javascript
tlr.quickLinks.open();
```

### Get quick call links and support codes using code only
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

### Applying the support code on the 3rd party web pages

To enable 3rd party website or web app for remote support using Talaria (video calling, coborwsing...), you need to add just one line of code and load one small js file:

```html
<script src="https://cdn.talaria.solutions/client/v1/tlr-scm.min.js"></script>
```  

There are several configuration options that can be passed. In the example above, our default support widget will be shown. To see what it looks like, you can visit our [widget demo page](https://rtc.talaria.solutions/demo/widget.html). Notice the purple Talaria logo in the lower right corner of the page. If you click on it, the dialogue will open, asking you to apply a 12-digit support code. You can generate support codes from our [demo page](https://rtc.talaria.solutions/demo/). Once the code is applied, it will be saved in session storage until it expires (in 60 minutes), and the visitor will be connected to the Talaria server, ready to accept the call or cobrowsing request. Clicking on the widget again will show information about the applied code and provide an option for the code to be removed, and the user will be disconnected from the Talaria server. To enable remote support cobrowsing to cover the whole website or web app, the Talaria widget should be loaded on each page.

If you pass data-show_widget=false to the widget, it won't be shown, and you can apply, show info and remove the support code programmatically (see below).

#### Customizing the support widget

You can provide your own support widget icon and style by using data-widget_img and data-widget_style optional parameters:

```html
<script src="https://cdn.talaria.solutions/client/v1/tlr-scm.min.js" data-show_widget=true data-widget_img="https://mydomain.com/myimage.png"  data-widget_style="width:100px"></script>
``` 

#### Setting the language

You can set the UI language. English is the default, and in addition to English, at the moment, Serbian (code 'sr_Latn') and Norwegian (code 'no') are supported.

```html
<script src="https://cdn.talaria.solutions/client/v1/tlr-scm.min.js" data-widget_lang="no"></script>
``` 

#### Enabling support without the visible widget, using JS API

You can load the widget code without showing the widget itself and then use our JS API. First, load the code on each page with data-show_widget=false option:

```html
<script src="https://cdn.talaria.solutions/client/v1/tlr-scm.min.js" data-show_widget=false></script>
```  

#### Opening the support code dialogue

```javascript
 tlr.supportCode.open();
```
If there is the code is not yet applied, or if it is expired when you open it, the apply code screen will be shown. If the valid code is applied, it will show info about the code and the option to remove the code and disconnect.

#### Applying the code without showing the default dialogue

```javascript
 tlr.supportCode.applySupportCode('516825709161');
```

#### Removing the code and disconnecting without showing the default dialogue

```javascript
 tlr.supportCode.removeSupportCode();
```



