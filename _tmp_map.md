* [Check the availability of the map](http://goo.gl/dvc8uw)
* [Implement the legal notice](http://goo.gl/Eq2c2p)

### Create a map
First of all, you need to initialize the map **after the deviceready** event.
[`plugin.google.maps.Map.getMap()`](Map.getMap()) is a static method.
Since this plugin provides singleton map, if a map has not created, return the map, and if a map has created, return the same map instance.
You can not create multiple maps currently.
```js
document.addEventListener("deviceready", function() {
  // Define a div tag with id="map_canvas"
  var mapDiv = document.getElementById("map_canvas");

  // Initialize the map plugin
  var map = plugin.google.maps.Map.getMap(mapDiv);

  map.on(plugin.google.maps.event.MAP_READY, onMapInit);
});

function onMapInit(map) {
  // The map is shown in the map_canvas div tag.
}
```
----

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
    'zoom': true // Only for Android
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

----

###Embed a map into a div tag
You can also implement the map into your app design.
Declare the container DOM (such as DIV), then specify it.
```html
<div id='map_canvas' style='width:300px;height:300px'></div>
```
```js
var div = document.getElementById('map_canvas');
var map = plugin.google.maps.Map.getMap(div);
```
![embed map](https://raw.githubusercontent.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/embed_map.gif)

#### _important_
You must need to understand how to work this feature.
The plugin does not watch any effects for the DOM element, such as CSS position changing, dead or alive.
It means you can just tell the size and the position of the DOM element when you run `map.setDiv()`.
If you want to change the position of the map with the DOM element,
you need to call `map.refreshLayout()` (Don't too much).

Also, the map draws in the native view over the HTML browser view.
This means you can not overlay any HTMLs above the map.

#### _CSS transition_
Many CSS frameworks loves CSS transition because it's easy and powerful.
But W3C does not define the start event for CSS transition.
It means the plugin can not detect when the CSS transition starts.

One of the common questions is `How to slide the map with CSS?`.
This plugin does not watch the CSS positions and the above reason,
you need to take care the map position by yourself.

One solution is the hiding and showing.
See more the detailed explain in the [#50](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/issues/50)
![issue #50](https://cloud.githubusercontent.com/assets/167831/2947196/87f03036-d9f3-11e3-84cb-712a703fc6de.gif)
----

###Listen events
You can listen several events, such as map clicked.
Available events for Map class are the below:
 * MAP_CLICK
 * MAP_LONG_CLICK
 * MY_LOCATION_BUTTON_CLICK
 * CAMERA_CHANGE 
 * CAMERA_IDLE(iOS) 
 * MAP_READY
 * MAP_LOADED(Android)
 * MAP_WILL_MOVE(iOS)
 * MAP_CLOSE

**example1**
```js
var evtName = plugin.google.maps.event.MAP_LONG_CLICK;
map.on(evtName, function(latLng) {
  alert("Map was long clicked.\n" +
        latLng.toUrlValue());
});
```

**example2**
```js
document.addEventListener("deviceready", function()  {
  var div = document.getElementById("map_canvas");
  var map = plugin.google.maps.Map.getMap(div);

  map.on(plugin.google.maps.event.CAMERA_CHANGE, onMapCameraChanged);
}
function onMapCameraChanged(position) {
  var map = this;
  console.log(JSON.stringify(position));
}
```

----

###Change the map type
You can choose the map type using **setMapTypeId()** method.
Available map types are `ROADMAP`, `SATELLITE`, `HYBRID`, `TERRAIN` and `NONE`.
```js
map.setMapTypeId(plugin.google.maps.MapTypeId.HYBRID);
```
![map_type](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/map_type.png)

---

###Move the camera
Google Maps for mobile has a view camera.
You see the map via the camera, thus if you want to show a specific location, you need to move the camera.
To do that, this plugin provides **animateCamera()** and **moveCamera()** methods.
The **animateCamera()** moves the camera with animation, while the other hand without animation.
Default animation time of **animateCamera()** method is 5 seconds.
```js
map.animateCamera({
  'target': GOOGLE,
  'tilt': 60,
  'zoom': 18,
  'bearing': 140
});
```

Both methods take a callback function as the second argument.
This callback is involved when the movement is finished.
```js
map.moveCamera({
  'target': STATUE_OF_LIBERTY,
  'zoom': 17,
  'tilt': 30
}, function() {
  var mapType = plugin.google.maps.MapTypeId.HYBRID;
  map.setMapTypeId(mapType);
  map.showDialog();
});
```
![camera](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/camera.gif)

----

###Move the camera within the specified duration time
The **animateCamera()** acepts the duration time for animating with **duration** option.
If you want to animate slowly, you can specify the duration in millisecond.
```js
map.animateCamera({
  'target': GOOGLE,
  'tilt': 60,
  'zoom': 18,
  'bearing': 140,
  'duration': 10000
});
```

![map.animateCamera](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/animateCamera.gif)

----

###Get the camera position
If you want to know the camera position, just call **getCameraPosition()** method.
```js
map.getCameraPosition(function(camera) {
  var buff = ["Current camera position:\n",
      "latitude:" + camera.target.lat,
      "longitude:" + camera.target.lng,
      "zoom:" + camera.zoom,
      "tilt:" + camera.tilt,
      "bearing:" + camera.bearing].join("\n");
  alert(buff);
});
```

----

###Get my location
If you want to know where you are, just call **getMyLocation()** method.
```js
var onSuccess = function(location) {
  var msg = ["Current your location:\n",
    "latitude:" + location.latLng.lat,
    "longitude:" + location.latLng.lng,
    "speed:" + location.speed,
    "time:" + location.time,
    "bearing:" + location.bearing].join("\n");
  
  map.addMarker({
    'position': location.latLng,
    'title': msg
  }, function(marker) {
    marker.showInfoWindow();
  });
};

var onError = function(msg) {
  alert("error: " + msg);
};
map.getMyLocation(onSuccess, onError);
```
![image](https://googledrive.com/host/0B1ECfqTCcLE8R0h6T3dIdWFBOHM/getMyLocation.png)

----

###Get the visible region
If you want to know the coordinates of the corners (Left/Top and Right/Bottom), call the `map.getVisibleRegion()`.
```js
map.getVisibleRegion(function(latLngBounds) {
  alert(latLngBounds.northeast.toUrlValue() + ", " + latLngBounds.southeast.toUrlValue()); 
});
```

----

###Detect in the bounds or not
If you want to know the coordinate is in the region, use `contains` method of the [LatLngBounds](./LatLngBounds).
The [LatLngBounds](./LatLngBounds) object returns only with the `map.getVisibleRegion()` currently.
```js
map.getVisibleRegion(function(latLngBounds) {
  var point = new plugin.google.maps.LatLng(0, 0);
  var isContained = latLngBounds.contains(point);
  alert(point.toUrlValue() + " is" + (isContained ? " " : " not ") + " contained in this bounds.");
});
```
***
#Map Class Reference
Method | Return value | Description
----|------|----
[getMap()](Map.getMap()) | Map | Return the instance of a Map class. Plugin does not make multiple maps.
[isAvailable(Function)](./Map.isAvailable()) | Map | Check the availability of Google Maps Android API v2
[showDialog()](./Map.showDialog()) | void  | Open the map dialog.
[closeDialog()](./Map.closeDialog()) | void  | Hide the map dialog.
[getLicenseInfo(Function)](./Map.getLicenseInfo()) | void  | Return the license text of the Google Maps SDK.
[setCenter(LatLng)](./Map.setCenter()) | void  | Set the center position of the camera view.
[setZoom(Number)](./Map.setZoom()) | void  | Set the camera zoom.
[setMapTypeId(String)](./Map.setMapTypeId()) | void  | Change the map type. 
[setTilt(Number)](./Map.setTilt()) | void  | Change the angle of the camera view.
[animateCamera(CameraPosition)](./Map.animateCamera()) | void  | Change the camera position _with_ animation.
[moveCamera(CameraPosition)](./Map.moveCamera()) | void  | Change the camera position _without_ animation.
setMyLocationEnabled(Boolean) | void  | Set true if you want to show the MyLocation button.
setIndoorEnabled(Boolean) | void  | Set true if you want to show the indoor map.
setTrafficEnabled(Boolean) | void  | Set true if you want to show the traffic layer.
setCompassEnabled(Boolean) | void  | Set true if you want to show the compass button.
setAllGesturesEnabled(Boolean) | void  | Sets the preference for whether all gestures should be enabled or disabled.
[getMyLocation(Function, Function)](./Map.getMyLocation()) | void | The callback function will be involved with current your location as  [Location](./Location) data.
[getCameraPosition(Function)](./Map.getCameraPosition()) | void | The callback function will be involved with current camera position as  [CameraPosition](./CameraPosition) data.
addMarker(options) | [Marker](./Marker) | Add a marker on the map. See [Marker](./Marker) class
addCircle(options) | [Circle](./Circle) | Add a circle on the map. See [Circle](./Circle) class.
addPolygon(options) | [Polygon](./Polygon) | Add a polygon on the map. See [Polygon](./Polygon) class.
addPolyline(options) | [Polyline](./Polyline) | Add a polyline on the map. See [Polyline](./Polyline) class.
addTileOverlay(options) | [TileOverlay](./TileOverlay) | Add a tile overlay on the map. See [TileOverlay](./TileOverlay) class.
addGroundOverlay(options) | [GroundOverlay](./GroundOverlay) | Add a ground overlay on the map. See [GroundOverlay](./GroundOverlay) class.
[setDiv(DOM node)](./Map.setDiv()) | void | Embed a map into the specified DOM node.
setVisible(boolean) | void | If set false, the map is hidden.
[setOptions(options)](./Map.setOptions()) | void | Set the attributions of the map
[clear()](./Map.clear()) | void | Remove all mark-ups, such as marker.
[refreshLayout()](./Map.refreshLayout()) | void | Force recalculate the map view location when the map is embedded.
[toDataURL(Function)](./Map.toDataURL()) | void | Generate the map screen capture image as base64 encoded data, like HTML5's Canvas.
[getVisibleRegion(Function)](./Map.getVisibleRegion()) | void | Get the latitude and longitude coordinates of the corner of the map as [LatLngBounds](./LatLngBounds).
remove() | void | Destroy the map completely.