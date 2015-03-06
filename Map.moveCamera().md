Change the camera position _without_ animation.

###Description
The map view is modeled as a camera looking down on a flat plane. The position of the camera (and hence the rendering of the map) is specified by [CameraPosition](./CameraPosition)

When you change the camera, you have the option of animating the resulting camera movement. 

---

###Code
```js
var GOOGLE = new plugin.google.maps.LatLng(37.422858, -122.085065);
map.moveCamera({
  'target': GOOGLE,
  'tilt': 60,
  'zoom': 18,
  'bearing': 140
}, function() {
  console.log("The animation is done");
});
```

-----

###Fit camera to multiple points
This plugin accepts multiple [LatLng](./LatLng) points to the `target` property.
You can pass either Array.[LatLng](./LatLng) or [LatLngBounds](./LatLngBounds).

If set, the plugin ignores `tilt`, `zoom` and `bearing` properties.
(Because Google Maps does not accept that values)

```js
var bounds = [
  new plugin.google.maps.LatLng(...),
  new plugin.google.maps.LatLng(...),
      ...
  new plugin.google.maps.LatLng(...)
];
map.moveCameraCamera({
  'target': bounds,
  'tilt': 40,   // ignored
  'zoom': 18,   // ignored
  'bearing': 0  // ignored
}, function() {

});
```