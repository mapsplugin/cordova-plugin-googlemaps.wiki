## DON'T USE THIS GUIDE ANYMORE. PLEASE USE [THIS ONE](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki/Tutorial-for-CrossWalk-Webview-Plugin-%28Android%29) INSTEAD


![](https://googledrive.com/host/0B1ECfqTCcLE8flR3QTBESkJQUnNRMXpyclZkdkJqVTJRSW1kVWg2QXZxYUpIS2JzTFBIUWs/crosswalk-landing-banner.jpg)
Intel Crosswalk-project can generate Apache Cordova application, but that includes Chromium engine inside the app.
The benefit of this is that JavaScript runs on V8 JavaScript engine, which is the same as Chrome Browser, your JavaScript runs faster than regular WebView JavaScript engine.

Since Crosswalk version 14.42.326.0, it supports the transparent background.
This is requirement condition to use this plugin.
Although the Crosswalk version 14.42.326.0 is not stable version, but you can use this plugin at least.

The PhoneGap-GoogleMaps-Plugin will support Crosswalk Project, but it's under the beta version currently.
It means there might be some bugs in the plugin.

To use this plugin with Crosswalk Project, please follow the below instructions.

###0. Requirement
```bash
$> npm install -g plugman
```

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

###2. Create a project
```bash
$> cd crosswalk-cordova-14.42.329.0-arm/
$> ./bin/create HelloMap com.example.myapp HelloMap
```

###3. Obtain the Google Maps API Key for Android
* Find the **keytool**.
 * OS X and Linux: ~/.android/

*Display the SHA-1 fingerprint
```bash
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```
![img](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/android_keystore.png)

* Go to [Google APIs Console](https://code.google.com/apis/console/).
* Register your project
* Turn on **Google Maps Android API v2**
* Go to **API Access** page.
* Click [Create New Android Key] button
* In the resulting dialog, enter the SHA-1 fingerprint, then a semicolon, then your application's package name.
* Write down the API Key
See [the official document: Get an Android certificate and the Google Maps API key]

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/api_console.png)

![img](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/api_key.png)

###4. Install this plugin
```bash
$> cd HelloMap/
$> plugman install --platform android --project . --plugin https://github.com/wf9a5m75/phonegap-googlemaps-plugin#test --variable API_KEY_FOR_ANDROID="YOUR_ANDROID_API_KEY_IS_HERE"
```

###5. Change the AndroidManifest.xml and HelloMap.java

In order to change the background color of the WebView as transparent, you need to modify the application settings **by your hand**.

Open `AndroidManifest.xml`, find `android:theme="@android:style/Theme.Black.NoTitleBar"`, then change to `android:theme="@android:style/Theme.Translucent.NoTitleBar"`.
![](https://googledrive.com/host/0B1ECfqTCcLE8flR3QTBESkJQUnNRMXpyclZkdkJqVTJRSW1kVWg2QXZxYUpIS2JzTFBIUWs/change_theme.png)


After that, open `src/com/example/myapp/HelloMap.java`, then add the following three lines like the below image.
```java
import org.xwalk.core.XWalkPreferences;﻿  // <!-- Add this line


@Override
protected void onXWalkReady() {
    XWalkPreferences.setValue(XWalkPreferences.ANIMATABLE_XWALK_VIEW, false);  // <!-- Add this line

    super.init();

    this.appView.setZOrderOnTop(true);  // <!-- Add this line

    // Set by <content src="index.html" /> in config.xml
    loadUrl(launchUrl);
}
```
![](https://googledrive.com/host/0B1ECfqTCcLE8flR3QTBESkJQUnNRMXpyclZkdkJqVTJRSW1kVWg2QXZxYUpIS2JzTFBIUWs/add_three_lines.png)


###6. Change the assets/www/index.html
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
$> cd HelloMap/
$> ./cordova/run android
```
![preview](https://googledrive.com/host/0B1ECfqTCcLE8flR3QTBESkJQUnNRMXpyclZkdkJqVTJRSW1kVWg2QXZxYUpIS2JzTFBIUWs/crosswalk-map.png)
