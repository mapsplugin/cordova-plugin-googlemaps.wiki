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
#Map Class Reference
Method | Return value | Description
----|------|----
getMap() | Map | Return the instance of a Map class. Plugin does not make multiple maps.
showDialog() | void  | Open the map dialog.
closeDialog() | void  | Hide the map dialog.
getLicenseInfo() | String  | Return the license text of the Google Maps SDK.
setCenter([LatLng](./LatLng)) | void  | Set the center position of the camera view.
setZoom(Number) | void  | Set the camera zoom.
setMapTypeId(String) | void  | Change the map type. Available map types are _MAP_TYPE_HYBRID_, _MAP_TYPE_SATELLITE_, _MAP_TYPE_TERRAIN_, _MAP_TYPE_NORMAL_, _MAP_TYPE_NONE_
setTilt(Number) | void  | Change the angle of the camera view.
animateCamera([CameraPosition](./CameraPosition)) | void  | Change the camera position _with_ animation.
moveCamera([CameraPosition](./CameraPosition)) | void  | Change the camera position _without_ animation.
setMyLocationEnabled(Boolean) | void  | Set true if you want to show the MyLocation button.
setIndoorEnabled(Boolean) | void  | Set true if you want to show the indoor map.
setTrafficEnabled(Boolean) | void  | Set true if you want to show the traffic layer.
setCompassEnabled(Boolean) | void  | Set true if you want to show the compass button.
getMyLocation(Function) | void | The callback function will be involved with current your location as  [Location](./Location) data.
getCameraPosition(Function) | void | The callback function will be involved with current camera position as  [CameraPosition](./CameraPosition) data.
addMarker(options) | [Marker](./Marker) | Add a marker on the map. See [Marker](./Marker) class
addCircle(options) | [Circle](./Circle) | Add a circle on the map. See [Circle](./Circle) class.
addPolygon(options) | [Polygon](./Polygon) | Add a polygon on the map. See [Polygon](./Polygon) class.
addPolyline(options) | [Polyline](./Polyline) | Add a polyline on the map. See [Polyline](./Polyline) class.
addTileOverlay(options) | [TileOverlay](./TileOverlay) | Add a tile overlay on the map. See [TileOverlay](./TileOverlay) class.
addGroundOverlay(options) | [GroundOverlay](./GroundOverlay) | Add a ground overlay on the map. See [GroundOverlay](./GroundOverlay) class.
geocode(options, Function) | void | Geocoding. See [Geocode](./Geocode) page.
