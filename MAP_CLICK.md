This event occurs when you click on the map.

###Code
```js
function onMapInit() {
  map.addEventListener(plugin.google.maps.event.MAP_CLICK, onMapClick);
}

function onMapClicked(latLng) {
  var map = this;
  map.addMarker({
   "position": latLng,
   "title": "The map was clicked at " + latLng.toUrlValue()
  }, function(marker) {
    marker.showInfoWindow();
  });
}
```