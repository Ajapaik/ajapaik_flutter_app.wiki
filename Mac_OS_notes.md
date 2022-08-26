Notes for installing Flutter for MacOS. Basic guide to follow is official installation guide. These notes are extension to it.
https://flutter.dev/docs/get-started/install/macos

Diskspace requirements
* 40GB iOS support dev (Flutter+Xcode)
* 80GB iOS+Android dev support (Flutter+Xcode+Android Studio+Java)

1.) prerequisites
* Update to OS to Big Sur (or later), else cocopods won't work
* Install Chrome
* Install latest JDK (oracle.com)

2) Xcode & Android Studio
* Easiest way to get Xcode is to download it with web browser from developer.apple.com
* Unpacking XIP happens automatically, move it to /Applications (`mv Xcode.app /Applications` in zsh)
* Android Studio can be downloaded from developer.android.com
* double-clicking on .dmg file should show a GUI where you can drag&drop it to Applications to install it
* Installing both in /Applications (not per-user ~/Applications) will help flutter doctor find them later

3.) Installing Flutter
* Install Flutter sdk 
* Add Flutter to PATH in .zshrc OR Android Studio doesn't find Dart SDK
```
export PATH=$PATH:/Users/zache/development/flutter/bin 
```
* run `flutter doctor` to see if there are problems (not installed in right location or similar)

4.) Installing Flutter MacOS denies the execution of the programs from unknown sources. You need to allow them case by case from preferences
* Apple menu > System Preferences, click Security & Privacy, then click General.
* https://stackoverflow.com/questions/58387606/flutter-app-running-error-dart-can-not-be-opened-developer-can-not-be-verified

5a.) Cocoapods not found / cannot installed
* Latest OS (requires Big Sur or later): `sudo gem install cocoapods`
* Older version: (Some flutter projects won't work): `sudo gem install cocoapods -v 1.8.4`

5b.) on ARM-based Mac
* using x86-version is supposed to work (`arch -x86_64 sudo gem install ffi`) ..except it doesn't solve the build..
* it seems like only choice is to use homebrew-thingy to get arm-version of ruby installed to get it working
* ruby is not supported properly in newer Macs anyway so you need homebrew version anyway: https://betterprogramming.pub/ruby-on-apple-silicon-m1-macs-fb159849b2f5

6.) installing homebrew
* on ARM-based macs installing homebrew (brew.sh):
https://stackoverflow.com/questions/20381128/installing-homebrew-on-macos
* -> resume instructions to install homebrew version of ruby:
https://stackoverflow.com/questions/64901180/how-to-run-cocoapods-on-apple-silicon-m1
* -> install cocoapods and ffi on homebrew version of ruby (not the apple-version): https://stackoverflow.com/questions/64901180/how-to-run-cocoapods-on-apple-silicon-m1

* make sure you don't have wrong version of cocoapods or you get build failures: `sudo gem uninstall cocoapods`
* install with homebrew: `brew install cocoapods`
* also install ffi same way (if not installed already): `brew install ffi`

8.) Fix for error "Failed to install android-sdk: "java.lang.NoClassDefFoundError: javax/xml/bind/annotation/XmlSchema"
* Enable Android SDK command-line tools from Android Studio 
* Prefences -> Appearance & Behavior -> System settings -> Android SDK -> SDK tools -> Android SDK Command-line Tools (latest) 

9.) For running debug-code on iOS (iproxy error case)
* https://stackoverflow.com/questions/71359062/iproxy-cannot-be-opened-because-the-developer-cannot-be-verified
```
cd flutter/bin/cache/artifacts/usbmuxd
sudo xattr -d com.apple.quarantine iproxy
```

# Tips
* build from command line to test that simple flutter build works: `flutter build <platform>` where `<platform>` is one of supported platforms (web, android, ios, macos, linux)

# Apple login expired
* Xcode sign in will expire and stop working at some point. People have had problems with it for years.
* https://developer.apple.com/forums/thread/100020
* https://developer.apple.com/forums/thread/656161
* Apple claims to fix it and it breaks again and again.. At that point you are locked out from making builds.
