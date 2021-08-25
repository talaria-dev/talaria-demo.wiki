The online presence of the person (user) can be checked using the “isUserOnline” method, which returns true if the given username is online, or false if not online at the moment.

```javascript
tlr.isUserOnline('qc-7dd94a7-jo');
```

Also, by listening to the “[onlinepresencechanged](https://github.com/talaria-dev/talaria-demo/wiki/Events#onlinepresencechanged)” event, that is triggered whenever a user enters (online) or leaves the room (offline), the user’s online status can be determined. See the “onlinepresencechanged” event.
