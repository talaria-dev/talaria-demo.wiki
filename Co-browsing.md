### What is co-browsing?

Co-browsing, also known as collaborative browsing, is a method of synchronizing browser access across two or more devices to the same site or sites. In co-browsing, one user controls browsing, and the other user’s interface automatically follows the lead of the other party. For example, if the controlling user brings his mouse cursor over to click a link on the web page, the collaborative user’s mouse cursor will also move over to that link. Yes, it is a perfect way for the support agent to help the customer accomplish the task at hand!

### How is it different from screen sharing?

1. Most important - it enables remote control instead of just viewing the screen!
2. It works in mobile browsers. Yes, you can connect and remotely see and control the web page opened on iPhone (Safari for iOS) or Android device (Chrome for Android).
3. It provides enhanced privacy and security compared to screen sharing tools since the remote support agent can only see the browser page in question.
4. It’s easier and simpler for the remote user since there is no browser screen access consent to go through and often confusing choice of screen/window to share.


To start the co-browsing session, call the ```requestConnection``` method and pass the username as an argument.

```javascript
tlr.cobrowsing.requestConnection('123-John Doe');
```

### Co-browsing continuity

Co-browsing continuity is the process of auto-reconnecting two sides after page refresh, network loss, or similar events. When enabled, the session will be automatically re-connected without any user action.

Co-browsing continuity is enabled by default, and if you want to disable it, set ```enable_cobrowsing_continuity``` to true. Please note that this parameter needs to be set on both sides (agent and client) in order to take effect.

### Co-browsing continuity timeout

```cobrowsing_continuity_timeout``` parameter determines how long (in seconds) the continuity process should wait before cancelling auto-reconnect. The default value is 15 and this means that the agent side will try to auto-reconnect the client-side for 15 seconds. After that, reconnection will be cancelled and an agent will have to send a new request for cobrowsing to the client.

### Hiding elements
The client can select certain elements from being broadcasted to the agent. This can be achieved in two ways.

1. By setting ```enable_cobrowsing_continuity``` to ```false``` (on both sides) prompt dialogue will be shown to the client asking if he wants to hide some elements on the screen. If the client chooses to accept, UI will be presented to the client enabling him to point on elements that need to be hidden.

2. If ```enable_cobrowsing_continuity``` is set to ```true``` (default), the user will not have any UI to interact with and this functionality needs to be implemented manually. Implement this by adding the ```.rr-block``` class on an element in the DOM that needs to be hidden from the other side and that's it. Make sure to do this before the co-browsing session is started.

### Known issues

On iOS Safari, you can't control another side (being an agent). You can only be controlled side (client).