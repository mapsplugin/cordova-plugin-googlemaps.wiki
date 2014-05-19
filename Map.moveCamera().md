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