### Problem

The game does not start on an iOS device.

### Reason

There is a bug in the *WebKit* version of *iOS7* which leads into a security error when a game allocate all possible *WebSQL* at once. This is what the *Custom Wars: Tactics* game tries to do. At the moment the bug is still not fixed in *iOS 7.0.3* by Apple.

[Article about that problem](http://www.mobilexweb.com/blog/safari-ios7-html5-problems-apis-review)

### Workaround

You can place the *Custom Wars: Tactics* application on the home screen. This means the game does not have *Just-in-Time compilation* support, but seems to be able to run smooth on iPad4 and maybe iPad2 (which would support at least A5 devices). Some reports says that home screen applications may freeze your device. In this case you have to hard reboot your device by holding power and home for a longer period of time. Anyway this bug could not reproduced on *iOS7.0*.

This issue will be fixed in future by us with a workaround to play in your normal browser window *( Mobile Safari )* or by directly Apple. Hopefully the last will be the case, because this workaround does not really solve the bug.