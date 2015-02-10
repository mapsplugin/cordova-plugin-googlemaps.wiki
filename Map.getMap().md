The `Map.getMap()` is a static method. You can grab a map instance.

###Description
The `Map.getMap()` method returns an instance of the map class.
The plugin initializes the native SDK and other things, which takes a few seconds.
The `MAP_READY` event is fired when the map is ready to go.

This plugin generates **only one map instance** using the `Map.getMap()` method.
In general, you may want to create multiple maps, but this plugin doesn't allow it.

###Parameters
```js
Map.getMap(div, params);
```
The first parameter is checked to see if it's a dom element. If it is not a dom element it will be treated as map initialization options and the second value will be ignored. If it is a dom element it will be used and the params parameter will be set as map initialization options.

###Code
```js
var map = plugin.google.maps.Map.getMap();
map.addEventListener(plugin.google.maps.event.MAP_READY, function onMapInit(map) {
  // The map is initialized, then show a map dialog
  map.showDialog();
});
```
![Map.getMap()](https://camo.githubusercontent.com/f76ab43e887388629deaf4bfd4bfb7c22a209b89/68747470733a2f2f7261772e6769746875622e636f6d2f77663961356d37352f70686f6e656761702d676f6f676c656d6170732d706c7567696e2f496d616765732f73637265656e636170747572652f696e697469616c697a655f6d6170312e706e67)

----

### Create a map with initialize options
You can intialize the map status with options.
This is useful when you want to show the specific location of the map.
```js
const GORYOKAKU_JAPAN = new plugin.google.maps.LatLng(41.796875,140.757007);

var map = plugin.google.maps.Map.getMap({
  'backgroundColor': 'white',
  'mapType': plugin.google.maps.MapTypeId.HYBRID,
  'controls': {
    'compass': true,
    'myLocationButton': true,
    'indoorPicker': true,
    'zoom': true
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
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/initialize_map2.png)
