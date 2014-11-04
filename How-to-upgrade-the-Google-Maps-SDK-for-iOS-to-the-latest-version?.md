The phonegap-googlemaps-plugin uses [Google Maps SDK](https://developers.google.com/maps/documentation/ios/) for iOS internally.
It is installed together with the googlemaps-plugin as `com.googlemaps.ios` package.

You may want to upgrade [Google Maps SDK](https://developers.google.com/maps/documentation/ios/), but the Cordova-CLI does not support the update mechanism.

The following instruction explains how to upgrade the Google Maps SDK for iOS by your hand.
Please follow the instruction.
Be careful, you need to replace **(your project name)** with your project name.

```bash
$> cd (your project directory)
$> mkdir work
$> cd work
$> curl -OL https://github.com/wf9a5m75/googlemaps-ios-sdk-for-phonegap/archive/master.zip
$> unzip master.zip
$> cp -R googlemaps-ios-sdk-for-phonegap-master/* ../plugins/com.googlemaps.ios/
$> cp -R googlemaps-ios-sdk-for-phonegap-master/* ../platforms/ios/(your project name)/Plugins/com.googlemaps.ios/
$> cp -R googlemaps-ios-sdk-for-phonegap-master/GoogleMaps.framework/Resources/GoogleMaps.bundle/ ../platforms/ios/(your project name)/Resources/GoogleMaps.bundle/
$> cd ..
$> rm -rf work
```

During the above process, you will see the following errors, but you can ignore.
```
$> cp -R googlemaps-ios-sdk-for-phonegap-master/* ../platforms/ios/DevApp/Plugins/com.googlemaps.ios/
cp: cannot overwrite directory ../platforms/ios/DevApp/Plugins/com.googlemaps.ios/GoogleMaps.framework/Headers with non-directory googlemaps-ios-sdk-for-phonegap-master/GoogleMaps.framework/Headers
cp: cannot overwrite directory ../platforms/ios/DevApp/Plugins/com.googlemaps.ios/GoogleMaps.framework/Resources with non-directory googlemaps-ios-sdk-for-phonegap-master/GoogleMaps.framework/Resources
cp: cannot overwrite directory ../platforms/ios/DevApp/Plugins/com.googlemaps.ios/GoogleMaps.framework/Versions/Current with non-directory googlemaps-ios-sdk-for-phonegap-master/GoogleMaps.framework/Versions/Current
```
