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
```bash
C:\> mkdir C:\test
C:\> cd test
C:\test> cordova create HelloMap com.example.myapp HelloMap
```

###2. Add platforms
```bash
C:\test> cd HelloMap
C:\test\HelloMap> cordova platform add android
```

###3. Link the project with Google Play Services library
```bash
C:\test\HelloMap> cd $(your_android_sdk_path)/extras/google/google_play_services/libproject/google-play-services_lib/
```

Confirm your available targets
```bash
$> android list target
```
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/installation_win/step3.gif)


Update the Google-Play-Services library. You might need to specify the target with the ID.
```bash
$> android update lib-project -p . -t 1
```

Go back to your project directory
```bash
$> cd HelloMap/platforms/android
```

Link to the Google-Play-Services library.
Remember, you need to specify the location using **relative path**.
```bash
$> android update -p . -l ../../(relative_path_to_google_play_services)/extras/google/google_play_services/libproject/google-play-services_lib/
Updated project.properties
Updated local.properties
```

Make sure there is a build.xml in the directory.
```bash
$> ls
AndroidManifest.xml  build.xml    libs     local.properties
proguard-project.txt proguard.txt project.properties README.txt
res    src
```

###4. _(Only for Android)_ Displaying the debug certificate fingerprint
* Find the **keytool**.
 * OS X and Linux: ~/.android/
 * Windows Vista and Windows 7: C:\Users\your_user_name\.android\
*Display the SHA-1 fingerprint
```bash
//OS X and Linux
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android

//Windows Vista and Windows 7
keytool -list -v -keystore "%USERPROFILE%\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android
```

###5a. Obtain the Google Maps API Key for Android
* Go to [Google APIs Console](https://code.google.com/apis/console/).
* Register your project
* Turn on **Google Maps Android API v2**
* Go to **API Access** page.
* Click [Create New Android Key] button
* In the resulting dialog, enter the SHA-1 fingerprint, then a semicolon, then your application's package name.
* Write down the API Key
See [the official document: Get an Android certificate and the Google Maps API key](https://developers.google.com/maps/documentation/android/start#get_an_android_certificate_and_the_google_maps_api_key)

###5b. Obtain the Google Maps API Key for iOS
* Go to [Google APIs Console](https://code.google.com/apis/console/).
* Register your project
* Turn on **Google Maps SDK for iOS**
* Click [Create new iOS key] button
* Enter one or more bundle identifiers as listed in your application's .plist file(com.example.myapp)
* Write down the API Key
See [the official document: Obtaining an API Key](https://developers.google.com/maps/documentation/ios/start#obtaining_an_api_key)

##6. Install this plugin
```bash
$> cordova plugin add https://github.com/wf9a5m75/phonegap-googlemaps-plugin --variable API_KEY_FOR_ANDROID=xxx --variable API_KEY_FOR_IOS=xxxx
```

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
```bash

// Copy the www/* into the platforms/(android | ios)/www
$> cordova prepare

$> cordova build
```

###9. Run the code on your device
```bash
//For Android
$> cordova run android

//For iOS
$> cordova run ios
```