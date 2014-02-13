First of all, you need to initialize the map plugin.
Call the **getMap()** method of the Map class.
The map class raises `MAP_READY` event when the map is initialized.
You can receive the event with either **addEventListener()** or **on()** method.
```js
var map = plugin.google.maps.Map.getMap();
map.addEventListener(plugin.google.maps.event.MAP_READY, function(map) {
  // The map is initialized, then show a map dialog
  map.showDialog();
});
```
