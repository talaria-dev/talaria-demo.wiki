To place the call, you need to use the performCall method and pass the username on the RTC server of the user that you want to call.

```javascript
tlr.performCall(username);
```

To initiate the call to somebody (e.g. between your users) you need to know the username that person has on the Talaria RTC server. Username on the RTC server gets assigned when the user connects to the RTC server and is set using init or configure methods with provided user param. Username is formed using prefix (optional), is and full_name in the user configuration param separated with the dash character:
```
<prefix>-<id>-<full_name>
```
Here are some examples:
```javascript
tlr.configure({ 
  user: {
    id: '0001', 
    full_name: 'Jon Doe' 
  },
  credentials: { 
    client_id: 'acme',
    client_token: '01234567890' 
  }
});
```

Once connected, the user will be registered with the username '-0001-Jon Doe'.

```javascript
tlr.configure({ 
  user: {
    prefix: 'acme1',
    id: '0001', 
    full_name: 'Jon Doe' 
  },
  credentials: { 
    client_id: 'acme',
    client_token: '01234567890' 
  }
});
```

Once connected, the user will be registered with the username 'acme1-0001-Jon Doe'.
To call Jon Doe in the examples above, in the first case, you will issue the command:

```javascript
tlr.performCall('-0001-Jon Doe');
```

and in the second case:
```javascript
tlr.performCall('acme1-0001-Jon Doe');
```

When you issue the command, is the username that you have specified present in the room where the current user is connected, you will see an outgoing call dialogue. If the given user is not online (or is non-existent), you will receive the message that the user is not online.

### Call continuity

Call continuity means that once the call is connected, it will be automatically re-established if it's interrupted unintentionally, e.g. if the network disconnects for a moment, or the page from which the call is established is refreshed. However, it is only re-established within the time frame defined by the call_continuity_timeout param, which defaults to 15 seconds. See more [here](https://github.com/talaria-dev/talaria-demo/wiki/Configuring-the-client#call_continuity_timeout).

### Ad hoc conference

When two users are in the call, any of them can add additional participants and create a conference with up to 4 persons. This can be done by calling additional users or accepting the incoming call. Read more [here](https://github.com/talaria-dev/talaria-demo/wiki/Ad-hoc-P2P-conference-calls).


