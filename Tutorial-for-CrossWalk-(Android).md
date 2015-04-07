![](https://googledrive.com/host/0B1ECfqTCcLE8flR3QTBESkJQUnNRMXpyclZkdkJqVTJRSW1kVWg2QXZxYUpIS2JzTFBIUWs/crosswalk-landing-banner.jpg)
Intel Crosswalk-project can generate Apache Cordova application, but that includes Chromium engine inside the app.
The benefit of this is that JavaScript runs on V8 JavaScript engine, which is the same as Chrome Browser, your JavaScript runs faster than regular WebView JavaScript engine.

Since Crosswalk version 14.42.326.0, it supports the transparent background.
This is requirement condition to use this plugin.
Although the Crosswalk version 14.42.326.0 is not stable version, but you can use this plugin at least.

The PhoneGap-GoogleMaps-Plugin will support Crosswalk Project, but it's under the beta version currently.
It means there might be some bugs in the plugin.

To use this plugin with Crosswalk Project, please follow the below instructions.


###1. Download Crosswalk and initialize

Download the crosswalk project files from https://download.01.org/crosswalk/releases/crosswalk/android/canary/

Use the upper version than version 14.42.326.0. Then unzip them.

After that, you need to move the `crosswalk-webview-14.42.xxx-arm` directory into `crosswalk-cordova-14.42.xxx-arm` as `xwalk_core_library`.

```bash
$> wget https://download.01.org/crosswalk/releases/crosswalk/android/canary/14.42.329.0/arm/crosswalk-cordova-14.42.329.0-arm.zip
$> wget https://download.01.org/crosswalk/releases/crosswalk/android/canary/14.42.329.0/arm/crosswalk-webview-14.42.329.0-arm.zip
$> unzip crosswalk-cordova-14.42.329.0-arm.zip
$> unzip crosswalk-webview-14.42.329.0-arm.zip

$> cd crosswalk-cordova-14.42.329.0-arm/
$> mv ../crosswalk-webview-14.42.329.0-arm xwalk_core_library  
```

###2. Link to 


###1. Create a project
```bash
$> cordova create HelloMap com.example.myapp HelloMap
```

###2. Add platforms
```bash
$> cd HelloMap/
$> cordova platform add android ios
```

###3. _(Only for Android)_ Displaying the debug certificate fingerprint
* Find the **keytool**.
 * OS X and Linux: ~/.android/

*Display the SHA-1 fingerprint
```bash
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```
![img](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/android_keystore.png)

###4a. Obtain the Google Maps API Key for Android
* Go to [Google APIs Console](https://code.google.com/apis/console/).
* Register your project
* Turn on **Google Maps Android API v2**
* Go to **API Access** page.
* Click [Create New Android Key] button
* In the resulting dialog, enter the SHA-1 fingerprint, then a semicolon, then your application's package name.
* Write down the API Key
See [the official document: Get an Android certificate and the Google Maps API key]

###4b. Obtain the Google Maps API Key for iOS
* Go to [Google APIs Console](https://code.google.com/apis/console/).
* Register your project
* Turn on **Google Maps SDK for iOS**
* Click [Create new iOS key] button
* Enter one or more bundle identifiers as listed in your application's .plist file(com.example.myapp)
* Write down the API Key
See [the official document: Obtaining an API Key](https://developers.google.com/maps/documentation/ios/start#obtaining_an_api_key)

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/api_console.png)

![img](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/api_key.png)

###5. Install this plugin
```bash
$> cordova plugin add plugin.google.maps --variable API_KEY_FOR_ANDROID="YOUR_ANDROID_API_KEY_IS_HERE" --variable API_KEY_FOR_IOS="YOUR_IOS_API_KEY_IS_HERE"
```
*In case of PhoneGap, you also need to use the Cordova CLI. Check out [PhoneGap Usage](./Phonegap-Usage).

###6. Change the www/index.html
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <script type="text/javascript" src="cordova.js"></script>
    <script type="text/javascript">
    var map;
    document.addEventListener("deviceready", function() {
      var div = document.getElementById("map_canvas");

      // Initialize the map view
      map = plugin.google.maps.Map.getMap(div);

      // Wait until the map is ready status.
      map.addEventListener(plugin.google.maps.event.MAP_READY, onMapReady);
    }, false);

    function onMapReady() {
      var button = document.getElementById("button");
      button.addEventListener("click", onBtnClicked, false);
    }

    function onBtnClicked() {
      map.showDialog();
    }
    </script>
  </head>
  <body>
    <h3>PhoneGap-GoogleMaps-Plugin</h3>
    <div style="width:100%;height:400px" id="map_canvas"></div>
    <button id="button">Full Screen</button>
  </body>
</html>
```


###7. Build and Run
For Android, just type these commands:
```bash
$> cordova build android
$> cordova run android
```
![preview](https://googledrive.com/host/0B1ECfqTCcLE8MU1CbUtNVUs3TEE/embed_map.gif)

If you want to run this plugin on Android Emulator, please read this page.
[Run on Android Emulator](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki/Android-Emulator)

For iOS, you need to install Node.js modules once before running.
```bash
$> npm -g install ios-sim ios-deploy
```

then type these commands:
```bash
$> cordova build ios
$> cordova run ios
```
![preview](https://googledrive.com/host/0B1ECfqTCcLE8MU1CbUtNVUs3TEE/embed_map_ios.gif)

In order to stop the app, [command] + [D]

### What's next?
There are many features! Check out the wiki page:
https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki