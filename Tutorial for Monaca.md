![Monaca](http://monaca.mobi/0513-images/logo.png) is a cloud development platform for PhoneGap / Apache Cordova.
This page explains how to build your app with this plugin on [Monaca](http://monaca.mobi/en/).

###1. Apply for Monaca
In order to use this plugin, you need to apply to the [**professional plan**](https://monaca.mobi/en/pricing).
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/plan.png)

###2. Add a project
Create a new project. For the test I selected the Minimum Template.
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/addProject.png)

###3. Download the plugins
Download this plugin and the dependenced plugins from Github.

* common
  * [phonegap-googlemaps-plugin.zip](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/archive/master.zip)
  * [phonegap-http-request.zip](https://github.com/wf9a5m75/phonegap-http-request/archive/master.zip)
* Android
  * [google-play-services.zip](https://github.com/MobileChromeApps/google-play-services/archive/master.zip)
  * [cordova-plugin-android-support-v4.zip](https://github.com/MobileChromeApps/cordova-plugin-android-support-v4/archive/master.zip)
* iOS
  * [googlemaps-ios-sdk-for-phonegap.zip](https://github.com/wf9a5m75/googlemaps-ios-sdk-for-phonegap/archive/master.zip)

###4. Import the zip files to the monaca
Open the *Manage Cordova Plugins* page from the menu `Config > Manage Cordova Plugin...`

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/menu-cordova-plugin.png)

Then import the zip files.
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/plugin_uploaded.png)

###5. Import or generate your KeyStore file
Monaca provides a default KeyStore, but the builded debug app does not use the default KeyStore for a wonder.
Then you will get a blank map.

In order to prevent the error, I recommend you import your KeyStore file or generate a new KeyStore file.

I explain how to generate a new KeyStore.

**(1) Clear the default key**

Open the Android Build page from the menu  `Config > Android KeyStore Settings...`.
Then click the [Clear and Generate New...] button.
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/clear_the_default_keystore.png)

**(2) Enter the KeyStore information**

Enter your KeyStore information.
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/generate_key.png)

**(3) Export the KeyStore**

Export the KeyStore to obtain the SHA-1 fingerprint.
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/export_signature.png)

**(4) Obtain the SHA-1 fingerprint**

Open your Terminal software or Command prompt, then type the below:
```bash
keytool -list -v -keystore (KeyStore file) -alias androiddebugkey -storepass android -keypass android
```
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/android_keystore.png)

###6. Upload the Developer and Distribution Certifications

In order to install your app on iOS, you need to upload the certification files.
Go to the page from the menu `Configs > iOS Build Settings...`

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/ios_certificate.png)


###7. Register your app package name and SHA-1 signature
Visit to [Google APIs Console](https://code.google.com/apis/console), then turn on **Google Maps Android API v2** and **Google Maps SDK for iOS**.
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/api_key.png)

###8. Edit the plugin.xml
In order to install the plugin with API keys, you need to modify the `plugin.xml` of this plugin.
You need to modify the below points:
* Remove `<preference name="API_KEY_FOR_ANDROID" />`
* Replace `$API_KEY_FOR_ANDROID` with your Google APIs key
* Remove `<preference name="API_KEY_FOR_IOS" />`
* Replace `$API_KEY_FOR_IOS` with your Google APIs key

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/plugin_xml.png)

###9. Change the www/index.html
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

###10. Build your app
Finally build your app. **The plugins are installed when you build your app ONLY!**

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/build.png)

Select the `Debug build`, then click the [Next] button.

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/build_panel.png)

After the building, you can install or download the APK.

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/build_complete.png)
