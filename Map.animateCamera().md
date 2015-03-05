Change the camera position with animation.

###Description
The map view is modeled as a camera looking down on a flat plane. The position of the camera (and hence the rendering of the map) is specified by [CameraPosition](./CameraPosition)

When you change the camera, you have the option of animating the resulting camera movement. The animation interpolates between the current camera attributes and the new camera attributes. 
Default animation time of animateCamera() method is 5 seconds.

---

###Code
```js
var GOOGLE = new plugin.google.maps.LatLng(37.422858, -122.085065);
map.animateCamera({
  'target': GOOGLE,
  'tilt': 60,
  'zoom': 18,
  'bearing': 140,
  'duration': 5000 // = 5 sec.
}, function() {
  console.log("The animation is done");
});
```
![Map.animateCamera()](https://googledrive.com/host/0B1ECfqTCcLE8R0h6T3dIdWFBOHM/map.animateCamera.gif)