Set the attributions of the map

###Description
You can change the camera view and the UIs.
This is useful when you want to show the specific location of the map.
Available options are `mapType`, `controls`, `gestures`, and `camera`.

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