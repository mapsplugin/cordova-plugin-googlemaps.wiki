###Android
```
$> cd (your project directory)
$> cordova plugin rm plugin.google.maps
$> cordova plugin add plugin.google.maps --variable API_KEY_FOR_ANDROID=
$> cordova plugin list
```

###iOS
```
$> cd (your project directory)
$> cordova plugin rm plugin.google.maps
$> ./platforms/ios/cordova/clean
$> cordova plugin add plugin.google.maps --variable API_KEY_FOR_IOS=
$> cordova plugin list
```