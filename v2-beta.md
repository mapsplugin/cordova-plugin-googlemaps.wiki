# Cordova GoogleMaps plugin for iOS and Android v2 (beta)

[What news in version 2?](https://github.com/mapsplugin/cordova-plugin-googlemaps/wiki/What-are-news-in-v2%3F)



## Why beta?

Masashi (who is the author of this plugin) wrote the plugin and tested it on his several devices.
But he feel it is not enough to test the plugin.
So during the tests with early developers, the plugin version 2 is still beta.

## How to install?

The latest Cordova-cli version is recommended.
And please install the plugin from the multiple_maps branch.

```
$> cordova --version
6.3.1  // At least 6.2.0 is good.

$> cordova platform add android@latest ios@latest

$> cordova plugin add https://github.com/mapsplugin/cordova-plugin-googlemaps #multiple_maps --variable API_KEY_FOR_ANDROID="<YOUR KEY>" --variable API_KEY_FOR_IOS="<YOUR KEY>"
```

## Migrate code from v1

See the [Migrate from v1 to v2](https://github.com/mapsplugin/cordova-plugin-googlemaps/wiki/Migrate-from-v1-to-v2)


## Getter synchronizing

The plugin version 2 synchronizes the class properties automatically.
It means you don't need to use callback anymore.

For example, 
```js

// version 1
marker.getPosition(function(position) {
  // to do something
});

// version 2
var position = marker.getPosition();
```
