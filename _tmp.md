With the phonegap-googlemaps-plugin, you can add a map into your application.
The plugin automatically handles access to Google Maps mobile SDKs.

##1. Install Java SE Development Kit
Java is required to build Android environment.
Please download Java SE Development Kit (**JDK**) from the Oracle web site.

* Java SE Development Kit 8 Downloads
(32 bit PC: Windows x86 / 64 bit PC:  Windows x64)
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

![Java install](https://googledrive.com/host/0B1ECfqTCcLE8VFFqRVRLb2hMUlk/java_install.jpg)

Java will be installed under the **"c:\Program Files\Java\jdk1.8.0_20"* directory.
Write down this directory path.

---

##2.Install Android SDK

###2.1 Download the Android SDK
You can download the Android SDK from here.
https://developer.android.com/sdk/index.html

After download the adt-bundle-windows-xxxxx.zip,
you will find the `eclipse`, `sdk` and `SDK Manager.exe`.

![](https://googledrive.com/host/0B1ECfqTCcLE8VFFqRVRLb2hMUlk/android directory.jpg)

###2.2 Create the "android" directory.
Create a directory with the name **android** under the `c:\Program Files`,
then move those file and directories into the directory.

###2.3 Must launch the eclipse at once
In order to generate the debug.keystore file which is really important file for Android,
you must launch the eclipse at once.
This generates the debug.keystore file under the "c:\Users\(you)\.android/".

---
###3. Install Apache Ant
Apache Ant is also required software.
Download from here.
http://mirror.tcpdiag.net/apache/ant/binaries/

Extract the zip file, then move the apache-ant-1.8.x directory to the "c:/Program Files/" directory.
![](https://googledrive.com/host/0B1ECfqTCcLE8VFFqRVRLb2hMUlk/apache-ant.jpg)
---

###4.Set system environment variables
You also need to setup the 

###
After the installation, you need to add the environment variable **%JAVA_HOME%**.
Open the "Control Panel > Advanced system settings > Environment Variables...".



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
Execute the below command.
```shell
C:\test\HelloMap> cordova plugin add plugin.google.maps --variable API_KEY_FOR_ANDROID="YOUR_API_KEY_IS_HERE"
```
*In case of PhoneGap, you also need to use the Cordova CLI. Check out [PhoneGap Usage](./Phonegap-Usage).

###6. Change the www/index.html
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <script type="text/javascript" src="cordova.js"></script>
    <script type="text/javascript">
    var map;
    document.addEventListener("deviceready", function() {
      var button = document.getElementById("button");
      button.addEventListener("click", onBtnClicked, false);

      var div = document.getElementById("map_canvas");
      map = plugin.google.maps.Map.getMap(div);
    }, false);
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


###7. Run the code on your device
```shell
C:\test\HelloMap> cordova build android
C:\test\HelloMap> cordova run android
```

![demo](https://raw.githubusercontent.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/embed_map.gif)

If you want to run this plugin on Android Emulator, please read this page.
[Run on Android Emulator](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki/Android-Emulator)

### If you get "map is null!" error...
This issues occurs because Google Maps Android API v2 uses Google Play Services library which provides as isolated APK.

Install the below apk.
https://play.google.com/store/apps/details?id=com.google.android.gms

For more detail, refer the stack overflow
[Running Google Maps v2 on the Android emulator](http://stackoverflow.com/questions/14040185/running-google-maps-v2-on-the-android-emulator)

### What's next?
There are many features! Check out the wiki page:
https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki