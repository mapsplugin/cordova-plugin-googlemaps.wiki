The callback function will be involved with current your location as Location data.

###Description
_Android_
This plugin uses Google Play Services framework, which has the [Location Client](https://developer.android.com/reference/com/google/android/gms/location/LocationClient.html).
If it is not available for some reason, try to grab your location using [Location Provider](http://developer.android.com/reference/android/location/LocationProvider.html).

_iOS_
Always use the [Core Location](https://developer.apple.com/library/ios/documentation/CoreLocation/Reference/CoreLocation_Framework/_index.html).

---
###Code
```js
map.getMyLocation(function(location) {
  var msg = ["Current your location:\n",
    "latitude:" + location.latLng.lat,
    "longitude:" + location.latLng.lng,
    "speed:" + location.speed,
    "time:" + location.time,
    "bearing:" + location.bearing].join("\n");

  map.addMarker({
    'position': location.latLng,
    'title': msg
  }, function(marker) {
    marker.showInfoWindow();
  });
});
```