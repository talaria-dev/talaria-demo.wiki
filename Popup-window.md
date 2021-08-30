You can open Talaria in a new window and separate it from the main website or an application. To do that you'll need to add a button on your main website or app and create an HTML page for the new popup window.

Once you are connected to the Talaria server in the popup page, you get disconnected from the main page and then connected again with a special ID. The reason for this is to be able to accept co-browsing requests on the main page while all calling and chat communication stays in the popup.

**NOTE: Due to the browser limitations, this functionality is not working in the Safari browser.**

### Button example

```html
<a href="../popup.html" target="popup" onclick="window.open('../popup.html','popup','width=600,height=500')">Open popup window</a>
```

### Popup HTML example

You can find an example file [here](https://github.com/talaria-dev/talaria-demo/blob/master/demo/popup.html).

Note that in our example popup.html, we are initializing tlr client with some sample contacts. You can test contacts status handling in our popup page by logging in to our demo in another browser using your credentials, and user name and id as you see set in popup page: id:123, full_name: John Doe or id:456, full_name: Jane Doe.

