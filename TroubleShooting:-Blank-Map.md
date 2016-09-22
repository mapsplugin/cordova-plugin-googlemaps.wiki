Some people get this error **"Blank Map"** when they try for the first time.

<img src="https://cloud.githubusercontent.com/assets/2962350/3624237/23579664-0e5a-11e4-9828-e7e7a6b0eb1b.png" width="300" style="border:1px solid black">

There are several reason. Check the bellow points:
##1. Do you use Android emulator?
Since this plugin uses Google Maps Android API v2, you need to use "Google APIs x86 (Google Inc.)".
![](https://cloud.githubusercontent.com/assets/167831/3624079/2fe6408a-0e58-11e4-8abc-bccf1a6fceda.png)

##2. Did you turn on the switches?
You might forget turning on the switches of **Google Maps Android API v2** and **Google Maps SDK for iOS** at Google APIs Console.
![](https://cloud.githubusercontent.com/assets/167831/3679916/e01bfd50-12a9-11e4-8b99-18cd4c9a825d.png)

##3. Is your API key correct?
You need to register your SHA-1 fingerprint to Google APIs console.
Follow the instruction:

- [Mac User](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki/Tutorial-for-Mac#3-only-for-android-displaying-the-debug-certificate-fingerprint)
```bash
$> keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```
- [Windows User](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki/Tutorial-for-Windows#3-displaying-the-debug-certificate-fingerprint)
```shell
C:\test\HelloMap\platforms\android> keytool -list -v -keystore "%USERPROFILE%\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android
```
- Meteor (with cordova) on Linux
```shell
$ keytool -list -v -keystore ~/.meteor/android_bundle/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

##4. Have you registered your package name with the above sign correctly?
![img](https://cloud.githubusercontent.com/assets/167831/3547138/d1bd9d08-0891-11e4-80bd-2f500e5ff522.png)

Also check for the iOS setting.
![screen shot 2014-07-23 at 1 42 51 pm](https://cloud.githubusercontent.com/assets/167831/3679946/2cf4eee8-12aa-11e4-973a-d8e762075d98.png)

##5. Using OnsenUI 1/2?
If you are using OnsenUI and get the *plugin.google.maps.event.MAP_READY* event to work but you still don´t see the map, maybe there is a div blocking your native map, the plugin make it best to avoid this blocking div´s (setting the transparency), but sometimes it just can’t handle all scenarios, in that case look for a parent div without the transparency, and set the transparency with CSS/JS. Use chrome inspect devices tool for easy find and fix.

![osen ui fix](http://i.imgur.com/b54Lnxq.png)

Add `background-color: rgba(0, 0, 0, 0);` to those possible blocking divs.

