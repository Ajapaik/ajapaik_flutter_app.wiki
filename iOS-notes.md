For running test-application (debug mode) on iOS device.

0) you need Apple ID for both the iOS device and macOS device that you will also need to use to download Xcode.

1) upgrade to newest iOS available
* otherwise Xcode and the debug-bridge just doesn't show your iOS device if it has too old version
* this of course isn't told you anywhere, it just doesn't work
* debugging on older devices and iOS versions? maybe if you have older Xcode and macOS maybe?

2) disable face ID, passcode and lock screen (under brightness and display)
* prevent locking when waiting upload and application start

3) developer-menu (last in settings) is only available when connected to MacOS device and Xcode is running

4) iOS device should show up as "iPhone (mobile)" instead of simulator to be able to upload code to it, if it doesn't see [[Mac_OS_notes]] (usbdemux or iproxy permissions)

5) Code signing needs to be setup: select team (personal team) for single developer in Runner if it isn't selected automatically. (See Flutter.dev install instruction to select team). Bundle identifier should be something that isn't used in order to remove error (this is ambigous what the rules are).

6) On iOS side, Settings -> Privacy -> Local Network needs to be enabled so application can run (unsure why exactly it needs that permission even if application isn't doing anything over network, flutter/dart internals maybe?)

7) After uploading the application to iOS, go to settings to set the signature "trusted": if you delete the application in between you need to allow it again. You can't allow signature before you have uploaded your code to the device.
* Settings -> General -> VPN & Device Management
* set the application to trusted to be able to run and debug
* stop and launch again from mac-side after setting to trusted

8) Xcode can still complain about signing after setting it up. Builds in Xcode will just fail. Just use Android Studio to upload and debug.
You need to keep Xcode running (just use a dummy project) so that the debug-bridge to iOS-device is up.

To actually release signed code (app store) there are two things: 
* you need paid account to release anything in app store (https://developer.apple.com/support/compare-memberships/)
* you need to generate certificate that you will need to send to Apple (https://ioscodesigning.com/generating-code-signing-files/)

-> during development and testing you don't "need" signing and certificate but you need to re-add trust on the device if you happen to delete the build between testing for some reason -> if there is a way to disable the check that would be useful during development

# ios version
* ios version 8 is not generally support by tools -> check something newer is set to IPHONEOS_DEVELOPMENT_TARGET

# push notifications
* push notifications need paid developer account: disable this in xcode settings when using free developer account
* in xcode, go to project, signing and capabilites for this and delete
* unclear why this is wanted by some dependency
