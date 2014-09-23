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
}
```

![](https://googledrive.com/host/0B1ECfqTCcLE8MU1CbUtNVUs3TEE/embed_map.gif)

*Related pages*
* [Create a map with initialize options](http://goo.gl/ZX2JtC)
* [Check the availability of the map](http://goo.gl/dvc8uw)
* [Show a map with full screen](http://goo.gl/LuKwqW)

----

###How does the plugin work?
As of version 1.2.0, you can put any HTMLs on the map.
You need to understand how this works.

The map is native view, not JavaScript.
It means the map and the browser are different view, the map is not rendered on the browser view, such as HTML.

In order to put HTML contents on the map, the map places under the browser view.
And HTML background color must be transparent (The plugin changes automatically).

If you want to change the background color of your app, use [`map.setBackgroundColor()`](http://goo.gl/YH4CQ0)

![](https://googledrive.com/host/0B1ECfqTCcLE8R0h6T3dIdWFBOHM/mechanism.png)

----

###Put HTML elements on the map
You can put any HTMLs on the map, such as button and input field.
The html elements under the map_canvas div, the plugin watches their position.
```html
<div id="map_canvas">
  <div id="searchBox">
    <input type="text" id="query" size="30" />
    <button id="searchBtn">Search</button>
  </div>
</div>
```
Example:

<img src="https://lh6.googleusercontent.com/J4rKZA661J6PJcrmNadOU5Yzvy1n5grnERNugIkEHmziz6j7uqu9xz4pb2UFWNlUR74x18z7ZDQJKqqJQhVcD1JNqmkXPcehSnZlp-iai22CmenRumt1p119fjRX5uxsKg" height="350">

---
###map.setDebuggable()
`map.setDebuggable( true )` allows you to confirm where is the clickable regions visually.

![](https://googledrive.com/host/0B1ECfqTCcLE8R0h6T3dIdWFBOHM/map.setDebuggable.gif)

---
###map.setClickable()
If you want to show your HTML above the map, such as sidebar,
you need to use `map.setClickable( false )` before showing it.

Because the plugin watches **ONLY** under the map_canvas div, not others.
That's why you need to call `map.setClickable( false )` to be clickable the HTML (sidebar),
then call `map.setClickable( true )` after closing.

![](https://googledrive.com/host/0B1ECfqTCcLE8R0h6T3dIdWFBOHM/sidebar.gif)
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
  alert(latLngBounds.northeast.toUrlValue() + ", " + latLngBounds.southwest.toUrlValue()); 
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
[setBackgroundColor(String)](http://goo.gl/YH4CQ0) | void | Set the attributions of the map
[clear()](./Map.clear()) | void | Remove all mark-ups, such as marker.
[refreshLayout()](./Map.refreshLayout()) | void | Force recalculate the map view location when the map is embedded.
fromLatLngToPoint([LatLng](./LatLng)) | [x, y] | Converts latitude, longitude to pixels from left-top.
fromPointToLatLng([x,y]) | [LatLng](./LatLng) | Converts pixels from left-top to latitude, longitude.
[toDataURL(Function)](./Map.toDataURL()) | void | Generate the map screen capture image as base64 encoded data, like HTML5's Canvas.
[getVisibleRegion(Function)](./Map.getVisibleRegion()) | void | Get the latitude and longitude coordinates of the corner of the map as [LatLngBounds](./LatLngBounds).
remove() | void | Destroy the map completely.