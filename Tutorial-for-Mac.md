With the phonegap-googlemaps-plugin, you can add a map into your application.
The plugin automatically handles access to Google Maps mobile SDKs.

To install this plugin, you need to prepare your API keys for both **Google Maps Android API v2** and **Google Maps iOS SDK**.
The below tutorial explains how to obtain the API keys, and how to install this plugin.
Please follow the each steps.

###0. Make sure
Before getting start this tutorial, please confirm your environment.
* Set the environment path to the **Android SDK Platform-tools* and **Android SDK Build-tools**
* Install [Apache Ant](http://ant.apache.org/)
* Set the JAVA_HOME to the environment path
```bash
$> which ant
/usr/local/bin/ant

$> which android
/android-sdk/tools/android

$> which git
/opt/local/bin/git

$> which unzip
/usr/bin/unzip

$> echo $JAVA_HOME
/System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home

$> cordova -v
3.4.0-0.1.3
```

Also you should install the latest versions.
![the latest versions of Android SDK platform-tools and Android SDK build-tools](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/installation_mac/step0.gif)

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
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/installation_mac/step4.gif)

###4a. Obtain the Google Maps API Key for Android
* Go to [Google APIs Console](https://code.google.com/apis/console/).
* Register your project
* Turn on **Google Maps Android API v2**
* Go to **API Access** page.
* Click [Create New Android Key] button
* In the resulting dialog, enter the SHA-1 fingerprint, then a semicolon, then your application's package name.
* Write down the API Key
See [the official document: Get an Android certificate and the Google Maps API key](https://developers.google.com/maps/documentation/android/start#get_an_android_certificate_and_the_google_maps_api_key)

###4b. Obtain the Google Maps API Key for iOS
* Go to [Google APIs Console](https://code.google.com/apis/console/).
* Register your project
* Turn on **Google Maps SDK for iOS**
* Click [Create new iOS key] button
* Enter one or more bundle identifiers as listed in your application's .plist file(com.example.myapp)
* Write down the API Key
See [the official document: Obtaining an API Key](https://developers.google.com/maps/documentation/ios/start#obtaining_an_api_key)
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/installation_mac/step5.gif)


###5. Download the plugin
Clone this repository under your project directory.
```bash
$> cd HelloMap/
$> git clone https://github.com/wf9a5m75/phonegap-googlemaps-plugin.git
```

###6. _(Only for iOS)_ Download the Google Maps SDK for iOS
You need to get the latest version of the Google Maps SDK for iOS.
The SDK is found in this page.
https://developers.google.com/maps/documentation/ios/start#getting_the_google_maps_sdk_for_ios

```bash
$> cd phonegap-googlemaps-plugin/GoogleMaps-SDK
$> curl -L -o GoogleMaps-iOS-1.7.2.zip https://dl.google.com/geosdk/GoogleMaps-iOS-1.7.2.zip
$> unzip GoogleMaps-iOS-1.7.2.zip
$> mv GoogleMaps-iOS-1.7.2/GoogleMaps.framework/ ./
$> cd ../../
```

###7. Install this plugin
```bash
$> cordova plugin add phonegap-googlemaps-plugin --variable API_KEY_FOR_ANDROID=<YOUR_ANDROID_API_KEY_IS_HERE> --variable API_KEY_FOR_IOS=<YOUR_IOS_API_KEY_IS_HERE>
```
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/installation_mac/step7.gif)

###8. Change the www/index.html
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <script type="text/javascript" src="cordova.js"></script>
    <script type="text/javascript">
    document.addEventListener("deviceready", function() {
      var button = document.getElementById("button");
      button.addEventListener("click", onBtnClicked, false);
    }, false);
    function onBtnClicked() {
      var map = plugin.google.maps.Map.getMap();
      map.addEventListener(plugin.google.maps.event.MAP_READY, onMapInit);
    }
    function onMapInit(map) {
      map.showDialog();
    }
    </script>
  </head>
  <body>
    <button id="button">Init a map</button>
  </body>
</html>
```


###9. Build and Run
For Android, just type these commands:
```bash
$> cordova build android
$> cordova run android
```

For iOS, you need to install Node.js modules once before running.
```bash
$> npm -g install ios-sim ios-deploy
```

then type these commands:
```bash
$> cordova build ios
$> cordova run ios
```
![preview](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/5a03761b88fb80893c6aafa010f9eed6132f0f62/installation_mac/preview.gif)