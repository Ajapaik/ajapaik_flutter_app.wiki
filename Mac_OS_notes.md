Notes for installing Flutter for MacOS. Basic guide to follow is official installation guide. These notes are extension to it.
https://flutter.dev/docs/get-started/install/macos

Diskspace requirements
* 40GB iOS support dev (Flutter+Xcode)
* 80GB iOS+Android dev support (Flutter+Xcode+Android Studio+Java)

1.) prerequisites
* Update to OS to Big Sur (or latest) cocopods won't work
* Install Chrome

2.) Installing Flutter MacOS denies the execution of the programs from unknown sources. You need to allow them case by case from preferences
* Apple menu > System Preferences, click Security & Privacy, then click General.
* https://stackoverflow.com/questions/58387606/flutter-app-running-error-dart-can-not-be-opened-developer-can-not-be-verified

3.) Flutter not found error: Add Flutter to path in .zshrc
```
export PATH=$PATH:/Users/zache/development/flutter/bin 
```
4.) Cocoapods not found / cannot installed
* Latest OS (requires Big Sur or later): `sudo gem install cocoapods`
* Older version: (Some flutter projects won't work): `sudo gem install cocoapods -v 1.8.4`

5.) Using Android support in macOS
* Install latest JDK
* Install Android Studio
* Install Flutter sdk
** Add Flutter to PATH in .zshrc OR Android Studio doesn't find Dart SDK

6. ) Fix for error "Failed to install android-sdk: "java.lang.NoClassDefFoundError: javax/xml/bind/annotation/XmlSchema"
* Enable Android SDK command-line tools from Android Studio 
* Prefences -> Appearance & Behavior -> System settings -> Android SDK -> SDK tools -> Android SDK Command-line Tools (latest) 

7. ) For running debug-code on iOS (iproxy error case)
* https://stackoverflow.com/questions/71359062/iproxy-cannot-be-opened-because-the-developer-cannot-be-verified
```
cd flutter/bin/cache/artifacts/usbmuxd
sudo xattr -d com.apple.quarantine iproxy
```
