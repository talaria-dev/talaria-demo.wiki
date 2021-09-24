You can open Talaria in a new window and separate it from the main website or an application. To do that you'll call the method ``` tlr.popup.open({ url: 'path_to_popup_page'})```.

Once you are connected to the Talaria server in the popup page, you get disconnected from the main page and then connected again with a special ID. The reason for this is to be able to accept co-browsing requests on the main page while all calling and chat communication stays in the popup.

#### Open popup window
```javascript
tlr.popup.open({
  width: 400, // default 500
  height: 500, // default 600
  url: 'http://example.com/popup.html' // default is 'popup.html'
});
```
The configuration object that you can pass is optional.

#### Close popup window
```javascript
tlr.popup.close();
```

#### Listen popup events
```javascript
tlr.on('popupopened', () => {});
tlr.on('popupclosed', () => {});
```

#### Check if popup is open
```javascript
tlr.popup.isOpen()
```

#### Popup HTML example

You can find an example file [here](https://github.com/talaria-dev/talaria-demo/blob/master/demo/popup.html).

