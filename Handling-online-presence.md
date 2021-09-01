The online presence of the person (user) can be checked using the `tlr.getUserPresence(username)` method, which returns the presence object if the given username is online, or `null` if not online at the moment.

Using, or setting presence is optional, and if not specifically set, the user will be available/online when connected to the Talaria server and offline when disconnected.

You can check your presence from `tlr.selfInfo.presence`. Note that `tlr.selfInfo` can be null if you are not connected to the rtc server.

```javascript
presenceObjectExample: {
  code: 'dnd',
  state: 'Do not disturb',
  status: 'On meeting...'
};
```

Also, by listening to the “[onlinepresencechanged](https://github.com/talaria-dev/talaria-demo/wiki/Events#onlinepresencechanged)” event, that is triggered whenever a user enters (online) or leaves the room (offline), or when the user changes his presence status, the user’s online status can be determined.

### Updating presence

You can change your presence info by calling the `tlr.updatePresence(code, status)` method and passing two parameters. `code` is a string that represents the state and can be one of `chat`, `away`, `dnd`, `xa`. `status` is a string which can be anything.

You can use `tlr.updatePresenceUi()` if you want to show a dialogue with a form for changing the presence options.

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

You can specify custom presence colours for presence states

```javascript
tlr.configure({
  presence_colors: {
    dnd: '#FB6C6C',
    away: '#ffaa00',
    chat: '#40ca71',
    xa: '#ddd'
  }
});
```

### xa/Invisible presence state

When a user sets his presence to 'xa'/Invisible he will still be connected to Talaria and see the online status of other users and will be able to call them, but he will appear offline to everybody else, and nobody will be able to call or message him.
