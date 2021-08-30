The online presence of the person (user) can be checked using the “isUserOnline” method, which returns true if the given username is online, or false if not online at the moment.

```javascript
tlr.isUserOnline('qc-7dd94a7-jo');
```

Also, by listening to the “[onlinepresencechanged](https://github.com/talaria-dev/talaria-demo/wiki/Events#onlinepresencechanged)” event, that is triggered whenever a user enters (online) or leaves the room (offline), the user’s online status can be determined.

### updatePresence

You can change your presence info by calling the `tlr.updatePresence(code, status)` method and passing two parameters. `code` is a string that represents the state and can be one of `chat`, `away`, `dnd`, `xa`. `status` is a string which can be anything.

You can change default state names by overriding `i18n` values when configuring the client.

```javascript
tlr.configure({
  i18n: {
    presence_state_names: {
      dnd: 'Do not disturb',
      away: 'Away',
      chat: 'Available',
      xa: 'Invisible'
    }
  }
});
```