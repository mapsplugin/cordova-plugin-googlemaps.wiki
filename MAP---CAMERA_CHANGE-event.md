```js
document.addEventListener("deviceready", function() {
  var map = plugin.google.maps.getMap();
  map.on(plugin.google.maps.event.CAMERA_CHANGE, onCameraChange);
});

function onCameraChange(cameraPosition) {
  var map = this;
  console.log(cameraPosition);
}
```