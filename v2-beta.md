# Cordova GoogleMaps plugin for iOS and Android v2 (beta)

## What is version 2?

The Cordova GoogleMaps plugin version 2 finally supports multiple maps in the same html file.
You can create your maps in the same html file for multiple locations.

All most all code is recreated, and the most code run in the background thread.
So it should be faster than version 1.

The greatest thing is the plugin recognizes all html element of the HTML.
You don't need to turn on/off `map.setClickable(true/false)` when you display your HTML on the map div (such as HTML dialogs).

## Why beta?

Masashi (who is the author of this plugin) wrote the plugin and tested it on his several devices.
But he feel it is not enough to test the plugin.
So during the tests with early developers, the plugin version 2 is still beta.

## How to install?

Please use the multiple_maps branch.

```
$> cordova plugin add https://github.com/mapsplugin/cordova-plugin-googlemaps #multiple_maps --variable API_KEY_FOR_ANDROID="<YOUR KEY>" --variable API_KEY_FOR_IOS="<YOUR KEY>"
```

## Migrate code from v1

Several methods are renamed in v2. Please rewrite your code.

<table>
<caption>method names</caption>
<tr><th>v1</th><th>v2</th></tr>
<tr><td>map.setCenter()</td><td>map.setCameraTarget()</td></tr>
<tr><td>map.setZoom()</td><td>map.setCameraZoom()</td></tr>
<tr><td>map.setBearing()</td><td>map.setCameraBearing()</td></tr>
<tr><td>map.setTilt()</td><td>map.setCameraTilt()</td></tr>
<tr><td>map.getCenter()</td><td>map.getCameraTarget()</td></tr>
<tr><td>map.getZoom()</td><td>map.getCameraZoom()</td></tr>
<tr><td>map.getBearing()</td><td>map.getCaneraBearing()</td></tr>
<tr><td>map.getTilt()</td><td>map.getCaneraTilt()</td></tr>
<tr><td>map.setBackgroundColor()</td><td>Environent.setBackgroundColor()</td></tr>
</table>
#### Version 1.x events
<table>
<tr><th>event name</th>
<th>Androide</th>
<th>iOS</th>
</tr>
<tr><td> event name </td><td> Android </td><td> iOS </td></tr>
<tr><td>-</td><td>-</td><td>-|-</td></tr>
<tr><td> MAP_CLICK </td><td> YES </td><td> YES </td></tr>
<tr><td> MAP_LONG_CLICK </td><td> YES </td><td> YES </td></tr>
<tr><td> MY_LOCATION_CHANGE </td><td> YES </td><td> NO </td></tr>
<tr><td> MY_LOCATION_BUTTON_CLICK </td><td> YES </td><td> YES </td></tr>
<tr><td> INDOOR_BUILDING_FOCUSED </td><td> YES </td><td> YES </td></tr>
<tr><td> INDOOR_LEVEL_ACTIVATED </td><td> YES </td><td> YES </td></tr>
<tr><td> CAMERA_CHANGE </td><td> YES </td><td> YES </td></tr>
<tr><td> CAMERA_IDLE </td><td> NO </td><td> YES </td></tr>
<tr><td> MAP_READY </td><td> YES </td><td> YES </td></tr>
<tr><td> MAP_LOADED </td><td> YES </td><td> NO </td></tr>
<tr><td> MAP_WILL_MOVE </td><td> NO </td><td> YES </td></tr>
<tr><td> MAP_CLOSE </td><td> YES </td><td> YES </td></tr>
<tr><td> OVERLAY_CLICK </td><td> YES </td><td> YES </td></tr>
<tr><td> INFO_CLICK </td><td> YES </td><td> YES </td></tr>
<tr><td> MARKER_DRAG </td><td> YES </td><td> YES </td></tr>
<tr><td> MARKER_DRAG_START </td><td> YES </td><td> YES </td></tr>
<tr><td> MARKER_DRAG_END </td><td> YES </td><td> YES </td></tr>
</table>

#### Version 2.x events
<table>
<tr><th>event name</th>
<th>Androide</th>
<th>iOS</th>
<th>arguments[0]</th>
</tr>
<tr><td> MAP_READY </td><td> YES </td><td> YES </td><td> none </td></tr>
<tr><td> MAP_CLICK </td><td> YES </td><td> YES </td><td>  LatLng </td></tr>
<tr><td> MAP_LONG_CLICK </td><td> YES </td><td> YES </td><td>  LatLng </td></tr>
<tr><td> MY_LOCATION_BUTTON_CLICK </td><td> YES </td><td> YES </td><td> none </td></tr>
<tr><td> INDOOR_BUILDING_FOCUSED </td><td> YES </td><td> YES </td><td> none </td></tr>
<tr><td> INDOOR_LEVEL_ACTIVATED </td><td> YES </td><td> YES </td><td>  building information </td></tr>
<tr><td> CAMERA_MOVE_START </td><td> YES </td><td> YES </td><td> true if the camera move start by gesture </td></tr>
<tr><td> CAMERA_MOVE </td><td> YES </td><td> YES </td><td>  CameraPosition </td></tr>
<tr><td> CAMERA_MOVE_END </td><td> YES </td><td> YES </td><td>  CameraPosition </td></tr>
<tr><td> POLYGON_CLICK </td><td> YES </td><td> YES </td><td> LatLng(clicked position) </td></tr>
<tr><td> POLYLINE_CLICK </td><td> YES </td><td> YES </td><td> LatLng(clicked position) </td></tr>
<tr><td> CIRCLE_CLICK </td><td> YES </td><td> YES </td><td> LatLng(clicked position) </td></tr>
<tr><td> GROUND_OVERLAY_CLICK </td><td> YES </td><td> YES </td><td> LatLng(clicked position) </td></tr>
<tr><td> INFO_CLICK </td><td> YES </td><td> YES </td><td> LatLng(marker position) </td></tr>
<tr><td> INFO_LONG_CLICK </td><td> YES </td><td> YES </td><td> LatLng(marker position) </td></tr>
<tr><td> INFO_CLOSE </td><td> YES </td><td> YES </td><td> LatLng(marker position) </td></tr>
<tr><td> INFO_OPEN </td><td> YES </td><td> YES </td><td> LatLng(marker position) </td></tr>
<tr><td> MARKER_CLICK </td><td> YES </td><td> YES </td><td> LatLng(marker position) </td></tr>
<tr><td> MARKER_DRAG </td><td> YES </td><td> YES </td><td> LatLng(marker position) </td></tr>
<tr><td> MARKER_DRAG_START </td><td> YES </td><td> YES </td><td> LatLng(marker position) </td></tr>
<tr><td> MARKER_DRAG_END </td><td> YES </td><td> YES </td><td> LatLng(marker position) </td></tr>
</table>

### removed the `xxxClicked` properties

The plugin version 2 does not support the `xxxClicked` properties anymore.
Please use `addEventListener() or on()` methods instead.

```js

// version 1
map.addMarker({
  position: ...
  markerClick: function(marker) {
    marker.showInfoWindow();
  }
});


// version 2
map.addMarker({
  position: ...
}, function(marker) {

  map.addMarker(plugin.google.maps.event.MARKER_CLICK, function() {
    map.showInfoWindow();
  });

});
```


## Getter synchronizing

The plugin version 2 synchronizes the class properties automatically.
It means you don't need to use callback anymore.

For example, 
```js

// version 1
marker.getPosition(function(position) {
  // to do something
});

// version 2
var position = marker.getPosition();
```

