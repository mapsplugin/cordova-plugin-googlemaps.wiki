### Create a map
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
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/initialize_map1.png)

### Create a map with initialize options
You can initialize the camera view when the map is initialized.
This is useful when you want to show the specific location of the map.
```js
const GORYOKAKU_JAPAN = new plugin.google.maps.LatLng(41.796875,140.757007);

var map = plugin.google.maps.Map.getMap({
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
    'rotate': true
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

***
#Map Class References
Method | Return value | Description
----|------|----
getMap() | Map | Return the instance of a Map class. Plugin does not make multiple maps.
showDialog() | void  | Open the map dialog.
closeDialog() | void  | Hide the map dialog.
getLicenseInfo() | String  | Return the license text of the Google Maps SDK.
setCenter(LatLng) | void  | Set the center position of the camera view.
setZoom(Number) | void  | Set the camera zoom.
setMapTypeId(String) | void  | Change the map type. Available map types are MAP_TYPE_HYBRID, MAP_TYPE_SATELLITE, MAP_TYPE_TERRAIN, MAP_TYPE_NORMAL, MAP_TYPE_NONE
getHashCode() | String  | Return the marker hash code.