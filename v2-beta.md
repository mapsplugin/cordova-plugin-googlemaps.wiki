# Cordova GoogleMaps plugin for iOS and Android v2 (beta)

**This is beta version of the Cordova GoogleMaps plugin version 2. The code won't change significantly, but it might be modified without announcing in advance**

[What news in version 2?](https://github.com/mapsplugin/cordova-plugin-googlemaps/wiki/What-are-news-in-v2%3F)
[How to install the v2-beta?]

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
