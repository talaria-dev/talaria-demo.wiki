### What is co-browsing?

Co-browsing, also known as collaborative browsing, is a method of synchronizing browser access across two or more devices to the same site or sites. In co-browsing, one user controls browsing, and the other user’s interface automatically follows the lead of the other party. For example, if the controlling user brings his mouse cursor over to click a link on the web page, the collaborative user’s mouse cursor will also move over to that link. Yes, it is a perfect way for the support agent to help the customer accomplish the task at hand!

### IMPORTANT DISCLAIMER

Co-browsing functionality is highly dependent of the website structure and code where is integrated. We cannot guarantee that it will work on any website. The main area that isn’t supported yet are the brand new browser features. As they get released and websites start implementing them, we might add support and fixes for specific cases, but in some cases those websites might not support co-browsing, at least not fully.

### How is it different from screen sharing?

1. Most important - it enables remote control instead of just viewing the screen!
2. It works in mobile browsers. Yes, you can connect and remotely see and control the web page opened on iPhone (Safari for iOS) or Android device (Chrome for Android).
3. It provides enhanced privacy and security compared to screen sharing tools since the remote support agent can only see the browser page in question.
4. It’s easier and simpler for the remote user since there is no browser screen access consent to go through and often confusing choice of screen/window to share.


### Co-browsing vs. Screen Sharing via Video Call (Talaria)

| **Feature / Aspect**         | **Co-browsing (Talaria)**                                                                                                                                  | **Screen Sharing via Video Call**                                                                                                 |
|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| **User Experience**          | ✅ Seamless: Agent sees and interacts with the same webpage as the user                                                                                      | ⚠️ Depends on user: User must manually select screen/window/tab to share                                                         |
| **Interactivity**            | ✅ Bi-directional: Both agent and user can click, scroll, and type (if enabled)                                                                              | ❌ View-only: Agent can only observe                                                                                               |
| **Installation Requirement** | 🔶 Requires **Talaria client library integration** into the website or app                                                                                              | ✅ No integration needed: User can share any screen—even external apps                                                           |
| **Privacy & Redaction**      | ✅ Fine-grained control: Sensitive data can be masked or blocked                                                                                             | ❌ No redaction: All content is visible unless manually hidden by user                                                            |
| **Performance**              | ✅ Lightweight: DOM-based, low bandwidth                                                                                                                     | ❌ Higher bandwidth: Video stream; may lag on slow networks                                                                       |
| **Device Support**           | ✅ Fully supports browsers and mobile web                                                                                                                    | ⚠️ Less reliable on mobile; permission issues may arise                                                                           |
| **Security & Compliance**    | ✅ Highly secure: Agent only sees what's on the shared page                                                                                                  | ❌ Higher risk: Agent may see unintended desktop content                                                                           |
| **Recording & Auditing**     | ❌ **Not available**: Co-browsing sessions are not recorded or auditable                                                                                     | ⚠️ **Peer-to-peer calls**: Not recorded<br>✅ **Conference calls**: Can record call including screen share (with consent)         |
| **Use Cases**                | ✅ Ideal for onboarding, in-app support, real-time guidance within web apps                                                                                  | ✅ Suitable for software troubleshooting, system-level issues, multi-app workflows                                                |
| **Ease of Use**              | ✅ Frictionless for users once integrated                                                                                                                    | ⚠️ User must manually grant screen share permissions                                                                              |
| **Limitations**              | ❌ Limited to integrated websites; cannot share OS or external app views <br>❌ **Co-browsing functionality is highly dependent on the structure and code of the integrated website. Compatibility cannot be guaranteed across all sites.** | ❌ No agent control; guidance relies on user following instructions                                                               |
| **Best For**                 | 🌟 Support within your SaaS, onboarding flows, guided navigation <br>🌟 **Ideal in situations where remote control is needed instead of just passive viewing** | 🔧 Troubleshooting external apps or OS-level issues, support for non-integrated environments                                      |


To start the co-browsing session, call the ```requestConnection``` method and pass the username as an argument.

```javascript
tlr.cobrowsing.requestConnection('123-John Doe');
```

### Co-browsing continuity

Co-browsing continuity is the process of auto-reconnecting two sides after page refresh, network loss, or similar events. When enabled, the session will be automatically re-connected without any user action.

Co-browsing continuity is enabled by default, and if you want to disable it, set ```enable_cobrowsing_continuity``` to false. Please note that this parameter needs to be set on both sides (agent and client) in order to take effect.

### Co-browsing continuity timeout

```cobrowsing_continuity_timeout``` parameter determines how long (in seconds) the continuity process should wait before cancelling auto-reconnect. The default value is 15 and this means that the agent side will try to auto-reconnect the client-side for 15 seconds. After that, reconnection will be cancelled and an agent will have to send a new request for cobrowsing to the client.

### Hiding elements
The client can select certain elements from being broadcasted to the agent. This can be achieved in two ways.

1. By setting ```enable_cobrowsing_continuity``` to ```false``` (on both sides) prompt dialogue will be shown to the client asking if he wants to hide some elements on the screen. If the client chooses to accept, UI will be presented to the client enabling him to point on elements that need to be hidden.

2. If ```enable_cobrowsing_continuity``` is set to ```true``` (default), the user will not have any UI to interact with and this functionality needs to be implemented manually. Implement this by adding the ```.rr-block``` class on an element in the DOM that needs to be hidden from the other side and that's it. Make sure to do this before the co-browsing session is started.

### Remote control

Co-browsing session starts in view only mode- user can show and lead the agent through the website. Agent can assume control over users page by opening menu (three dots icon next to the "Stop co-browsing"), and then clicking Remote Control button. Clicking it again, will stop remote control and return control to user. Please note, while remote control is enabled users actions on screen are not sent to agents screen, and in this mode, only agent should interact with the page.

### Annotations

User can use annotations feature to highlight certain areas on the screen for the agent. To enable annotations, user should click on the three dots icon on the co/browsing button ("Stop co-browsing") and then click on Annotations button. After that, user can click, hold and drag over screen to draw. Once user click the button again, annotations will be deleted and annotations mode will stop. Annotations cannot be used while remote control is enabled.

### Known issues

On iOS Safari, you can't control another side (being an agent). You can only be controlled side (client).