Set the attributions of the map

###Description
You can change the camera view and the UIs.
This is useful when you want to show the specific location of the map.
Available options are `mapType`, `controls`, `gestures`, and `camera`.

---

###Code
```js
var GORYOKAKU_JAPAN = new plugin.google.maps.LatLng(41.796875,140.757007);
map.setOptions({
  'mapType': plugin.google.maps.MapTypeId.HYBRID,
  'controls': {
    'compass': true,
    'myLocationButton': true,
    'indoorPicker': true,
    'zoom': true  //Only for Android
  },
  'gestures': {
    'scroll': false,  //Disable scrolling
    'tilt': false,    //Disable changing the tilt
    'rotate': false,  //Disable changing the bearing
    'zoom': false     //Disable changing the zoom
  },
  'camera': {
    'latLng': GORYOKAKU_JAPAN,
    'tilt': 30,
    'zoom': 15,
    'bearing': 50
  }
});
```