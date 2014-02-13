### Audience
This documentation is designed for people who familiar with JavaScript programming and object-oriented programming concepts. You should also familiar with PhoneGap and/or Apache Cordova. Additionally it would be preferred that you are familiar with Google Maps Android SDK v2 and/or Google Maps iOS SDK.

This conceptual documentation is designed to let you quickly start exploring and developing applications with the phonegap-googlemaps-plugin.

### Installation for Android
Step 1. Create a cordova project and add Android platform.
Please refer [the cordova document][3].
``` bash
$> cordova create ./mydir com.example.googlemap MyProject
$> cd mydir
$> cordova platform add android
```

Step 2. In the Cordova Android application you will need to put the following in your `res/xml/config.xml` file as a child to the plugin tag:
``` xml
<feature name="GoogleMaps">
  <param name="android-package" value="plugin.google.maps.GoogleMaps" />
</feature>
```

Step 3. You'll need to set up the **Google Play Services SDK** and link to it.
 * [Install the Google Play Services SDK for Android][4A]
 * [Import the Google Play Services SDK into Eclipse][4B]
 * Link the Google Play Services SDK library to your project. View the properties for the project, and navigate to the 'Android' tab. In the lower part of the dialog, click 'Add' and choose the 'google-play-services_lib' project from the workspace.
![google-play-services](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/google-play-services.png)

Step 4. Add these permissions and elements to your `AndroidManifest.xml`.
Please refer the more detailed exlpain in the [Google Maps Document][5].
``` xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES"/>
<!-- The following two permissions are not required to use
     Google Maps Android API v2, but are recommended. -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<!-- OpenGL ES version 2 -->
<uses-feature android:glEsVersion="0x00020000" android:required="true" />
<!-- Google Play Services SDK -->
<meta-data android:name="com.google.android.gms.version"
           android:value="@integer/google_play_services_version" />
```

Step 5. Still in your `AndroidManifest.xml`, add your Google Maps API key under the &lt;application&gt; tag.
Please refer the more detailed exlpain in the [Google Maps Document][6].
Replace YOUR_GOOGLE_MAPS_ANDROID_API_KEY_IS_HERE with your google maps api key.
``` xml
<meta-data
  android:name="com.google.android.maps.v2.API_KEY"
  android:value="YOUR_GOOGLE_MAPS_ANDROID_API_KEY_IS_HERE" />
<!-- for Google Play Services SDK -->
<meta-data
  android:name="com.google.android.gms.version"
  android:value="@integer/google_play_services_version" />
```

Step 6. From this plugin folder copy the `www/googlemaps-cdv-plugin.js`and `example/Simple/` files into your application's `assets/www` folder. Overwrite the existing index.html file.

Step 7. From this plugin folder copy the `src/android/` folder into your application's `src` folder.

### Installation for iOS
Step 1. First of all, download the latest SDK from the [official document][iOS1].

Step 2. Create a cordova project and add iOS platform.
Please refer [the cordova document][3].
``` bash
$> cordova create ./mydir com.example.googlemap MyProject
$> cd mydir
$> cordova platform add ios
```

Step 3. Install the SDK to your project following the [official document][iOS2].
![ios-project-settings](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/ios-project-settings.png)

Step 4. From this plugin folder copy the `www/googlemaps-cdv-plugin.js` and `example/Simple/` files into your application's `assets/www` folder. Overwrite the existing index.html file.

Step 5. From this plugin folder copy the `src/ios/` folder into your application's `Plugins` folder.

Step 6. In the Cordova iOS application you will need to put the following in your `config.xml` file as a child to the plugin tag:
``` xml
<feature name="GoogleMaps">
    <param name="ios-package" value="GoogleMaps" />
</feature>
```
Step 7. Under the group Resources, find your **[PROJECTNAME]-Info.plist**, add a new entry.
For the key, add **Google Maps API Key**, and its value is your **Google Maps API Key for iOS**.
![ios-project-settings2](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/ios-project-settings2.png)

[0]: https://developers.google.com/maps/documentation/android/
[1]: https://developers.google.com/maps/documentation/ios/
[2]: http://cordova.apache.org/
[3]: http://cordova.apache.org/docs/en/3.0.0/guide_cli_index.md.html#The%20Command-line%20Interface
[4A]: http://developer.android.com/google/play-services/setup.html#Install
[4B]: http://developer.android.com/tools/projects/projects-eclipse.html#ReferencingLibraryProject
[5]: https://developers.google.com/maps/documentation/android/start#specify_app_settings_in_the_application_manifest
[6]: https://developers.google.com/maps/documentation/android/start#get_an_android_certificate_and_the_google_maps_api_key

[iOS1]: https://developers.google.com/maps/documentation/ios/start#getting_the_google_maps_sdk_for_ios
[iOS2]: https://developers.google.com/maps/documentation/ios/start#adding_the_google_maps_sdk_for_ios_to_your_project
[iOS3]: https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/ios-project-settings.png
