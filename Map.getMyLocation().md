The callback function will be involved with current your location as Location data.

###Description
#####_Android_
As of version 1.2.0, the plugin uses [Fused location provider](https://developer.android.com/google/play-services/location.html) for Android 3.0 and higher. This might help to save the battery.
Android 2.3 uses [Location Client](https://developer.android.com/reference/com/google/android/gms/location/LocationClient.html).

However [requestLocationUpdates](https://developer.android.com/reference/com/google/android/gms/location/FusedLocationProviderApi.html) does not return for some cases.
If you are not satisfied, use HTML5 geolocation API.

#####_iOS_
Always use the [Core Location](https://developer.apple.com/library/ios/documentation/CoreLocation/Reference/CoreLocation_Framework/_index.html).

###enableHighAccuracy option
As of v1.2.0, you can specify `enableHighAccuracy` option that attempt to get your location with highest accuracy. 
```js
var opts = {
  enableHighAccuracy: true
};
map.getMyLocation(opts, onSuccess, onError);
```

---
###Code
```js
var onSuccess = function(location) {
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
};

var onError = function(msg) {
  alert("error: " + msg);
};
map.getMyLocation(onSuccess, onError);
```
![](https://camo.githubusercontent.com/92278e832cfbf64e0849da16e33e0cc4a4f45a63/68747470733a2f2f726177322e6769746875622e636f6d2f77663961356d37352f70686f6e656761702d676f6f676c656d6170732d706c7567696e2f496d616765732f73637265656e636170747572652f6d796c6f636174696f6e2e706e67)
