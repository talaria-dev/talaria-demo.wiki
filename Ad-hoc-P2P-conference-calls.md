Talaria supports ad hoc forming of P2P conference calls with up to 4 participants. This is peer-to-peer conferencing. By default, once more than 4 persons join the call it will automatically transition into the conference room for all participants. Any new person that tries to call one of the people in the conference room, if the call is accepted will be added into the room. In addition, there is a button that enables any call to be transitioned into the conference room, in case that users want to have screen sharing at the same time with video from the person that shares, or if they want to record the call. 

To create the conference call, the user (A) needs to start by calling the second person (B), and then when the call is established, while in the call, initiate the call to the third person (C). When the third person (C) accepts the call, he/she will also automatically connect with the second person (B), and the conference call is created. Additional persons can be added to the call by any user that is in the call by either calling out new users or accepting the incoming call from somebody. When the person that is in the conference hangs up the call, other participants in the call will remain connected to each other until the hangup.

If you have provided a contacts list to the Talaria client, your users will see the "Add to call" button once they are in the call and using this button they can add additional persons into the call- create the conference. See [here](https://github.com/talaria-dev/talaria-demo/wiki/Configuring-the-client#contacts) how to pass contacts to Talaria.

![Add to call button shown in the call](https://github.com/talaria-dev/talaria-demo/blob/master/documentation/images/add_to_call_button.png)

Clicking this button, show all contacts and the user can click any to add to the call.

![List of contact for the user to click and add to the call.](https://github.com/talaria-dev/talaria-demo/blob/master/documentation/images/choose_conntact_to_add.png)

If “single_incoming_call_only” param is set to true, that user will be prevented from participating in conference calls, and if already in the call any new incoming call to the user will be automatically rejected with a user busy message.