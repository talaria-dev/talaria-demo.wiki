To start the co-browsing session, call the ```requestConnection``` method and pass the username as an argument.

```javascript
tlr.cobrowsing.requestConnection('123-John Doe');
```

### Cobrowser continuity

Cobrowser continuity is the process of auto-reconnecting two sides after page refresh, network loss, or similar events. When enabled, the session will be automatically re-connected without any user action.

Cobrowser continuity is enabled by default, and if you want to disable it, set ```enable_cobrowsing_continuity``` to true. Please note that this parameter needs to be set on both sides (agent and client) in order to take effect.

### Cobrowser continuity timeout

```cobrowsing_continuity_timeout``` parameter determines how long (in seconds) the continuity process should wait before canceling auto-reconnect. The default value is 15 and this means that the agent side will try to auto-reconnect the client side for 15 seconds. After that, reconnection will be canceled and an agent will have to send a new request for cobrowsing to the client.  