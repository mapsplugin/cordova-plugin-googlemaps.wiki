The `Map.getMap()` is a static method. You can grab a map instance.

###Description
The `Map.getMap()` method returns an instance of the map class.
The plugin initializes the native SDK and other thing, it takes a few second.
The `MAP_READY` event is fired when the map is ready to go.

This plugin generates **only one map instance** using `map.getMap()` method.
In general, you may want to create multiple maps, but this plugin is not possible.

###Code
```js
var map = plugin.google.maps.Map.getMap();
map.addEventListener(plugin.google.maps.event.MAP_READY, function onMapInit(map) {
  // The map is initialized, then show a map dialog
  map.showDialog();
});
```
![Map.getMap()](https://camo.githubusercontent.com/f76ab43e887388629deaf4bfd4bfb7c22a209b89/68747470733a2f2f7261772e6769746875622e636f6d2f77663961356d37352f70686f6e656761702d676f6f676c656d6170732d706c7567696e2f496d616765732f73637265656e636170747572652f696e697469616c697a655f6d6170312e706e67)