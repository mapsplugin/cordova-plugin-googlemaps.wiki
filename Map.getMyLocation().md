The callback function will be involved with current your location as Location data.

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
![](https://googledrive.com/host/0B1ECfqTCcLE8R0h6T3dIdWFBOHM/getMyLocation.png)
