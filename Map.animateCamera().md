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
  'duration': 50000 // = 5 sec.
}, function() {
  console.log("The animation is done");
});
```
![Map.animateCamera()](https://camo.githubusercontent.com/1db156e2601c881c2ce22cb5f95d3fcf63f8d17b/68747470733a2f2f7261772e6769746875622e636f6d2f77663961356d37352f70686f6e656761702d676f6f676c656d6170732d706c7567696e2f496d616765732f73637265656e636170747572652f616e696d61746543616d6572612e676966)