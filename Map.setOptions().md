Creates a map with initialize options.
You can initialize the camera view when the map is initialized.
This is useful when you want to show the specific location of the map.

Also you can change the camera view and the UIs.
This is useful when you want to show the specific location of the map.
Available options are `mapType`, `controls`, `gestures`, `camera`, and `backgroundColor`.


```js
const GORYOKAKU_JAPAN = new plugin.google.maps.LatLng(41.796875,140.757007);

var map = plugin.google.maps.Map.getMap({
  'backgroundColor': 'white',
  'mapType': plugin.google.maps.MapTypeId.HYBRID,
  'controls': {
    'compass': true,
    'myLocationButton': true,
    'indoorPicker': true,
    'zoom': true // Only for Android
  },
  'gestures': {
    'scroll': true,
    'tilt': true,
    'rotate': true,
    'zoom': true
  },
  'camera': {
    'latLng': GORYOKAKU_JAPAN,
    'tilt': 30,
    'zoom': 15,
    'bearing': 50
  }
});
```
![](https://googledrive.com/host/0B1ECfqTCcLE8R0h6T3dIdWFBOHM/getMap_withOptions.png)

---

###Code
```js
const GOOGLE = new plugin.google.maps.LatLng(37.422848, -122.085565);
map.moveCamera({
  'target': GOOGLE,
  'tilt': 60,
  'zoom': 18,
  'bearing': 140
});
$(":checkbox").off();
$(":checkbox").on("change", function() {
  var optName = $(this).attr("id").replace("chk_", "");
  var options = {
    controls: {}
  };
  options.controls[optName] = $(this).is(":checked");
  map.setOptions(options);
});
```
![](https://googledrive.com/host/0B1ECfqTCcLE8R0h6T3dIdWFBOHM/map.setOptions.gif)