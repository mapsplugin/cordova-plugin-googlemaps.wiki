With the phonegap-googlemaps-plugin, you can add a map into your application.
The plugin automatically handles access to Google Maps mobile SDKs.

To install this plugin, you need to prepare your API keys for both **Google Maps Android API v2** and **Google Maps iOS SDK**.
But you **can not** create iOS application on Windows.

The below tutorial explains how to create an Android application, and obtain a Google Maps API Key.


###0. Make sure 
Before getting start this tutorial, please confirm your environment.
* Set the environment path to the **Android SDK Platform-tools* and **Android SDK Build-tools**
* Install [Apache Ant](http://ant.apache.org/)
* Set the JAVA_HOME to the environment path
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/installation_win/step0.gif)

Also you should install the latest versions of **Android SDK Platform-tools** and **Android SDK Build-tools**.
![the latest versions of Android SDK platform-tools and Android SDK build-tools](https://f.cloud.github.com/assets/167831/2423701/b7ebbcc6-ab9d-11e3-9431-47d7c6432ca2.JPG)

###1. Create a project
```shell
C:\> mkdir C:\test
C:\> cd test
C:\test> cordova create HelloMap com.example.myapp HelloMap
```

###2. Add platforms
```shell
C:\test> cd HelloMap
C:\test\HelloMap> cordova platform add android
```

###3. Displaying the debug certificate fingerprint
* Find the **keytool**
 * Windows Vista and Windows 7: C:\Users\your_user_name\.android\

*Display the SHA-1 fingerprint
```shell
C:\test\HelloMap\platforms\android> keytool -list -v -keystore "%USERPROFILE%\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android
```
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/installation_win/step4.gif)

###4. Obtain the Google Maps API Key for Android
* Go to [Google APIs Console](https://code.google.com/apis/console/).
* Register your project
* Turn on **Google Maps Android API v2**
* Go to **API Access** page.
* Click [Create New Android Key] button
* In the resulting dialog, enter the SHA-1 fingerprint, then a semicolon, then your application's package name.
* Write down the API Key
See [the official document: Get an Android certificate and the Google Maps API key](https://developers.google.com/maps/documentation/android/start#get_an_android_certificate_and_the_google_maps_api_key)
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/installation_win/step5.gif)

##5. Install this plugin
Download the plugin code from here: https://github.com/wf9a5m75/phonegap-googlemaps-plugin/archive/master.zip

And extract it under your project directory.

Then execute the below command.
```shell
C:\test\HelloMap> cordova plugin add ..\phonegap-googlemaps-plugin --variable API_KEY_FOR_ANDROID=<YOUR_API_KEY_IS_HERE>
```
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/installation_win/step6.gif)

###7. Change the www/index.html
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


###8. Copy & build
```shell
// Copy the www/* into the platforms/android/www
C:\test\HelloMap> cordova prepare

C:\test\HelloMap> cordova build
```

###9. Run the code on your device
```shell
C:\test\HelloMap> cordova run android
```

![demo](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/7jc0t.gif)