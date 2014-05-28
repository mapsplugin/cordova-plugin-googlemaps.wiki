###Add a Marker
The **map.addMarker()** method takes a single Marker options object literal, specifying the initial properties of the marker.

The following fields are particularly important and commonly set when constructing a marker:

Field Name | Type | Description
----|------|----
icon | String | The url of the icon image.
title | String | The content of the infoWindow.
snippet | String | The snippet of the infoWindow.
position | [LatLng](./LatLng) | The position of the marker.
visible | Boolean | false if you want to hide the ground overlay.
infoWindowAnchor |[x, y] | Specify the anchor of the InfoWindow
draggable | Boolean | Set true if you want to enable to drag the marker._**Important! Drag starts after long pressed on the marker.**_
flat | Boolean | Set true if you want to use a flat marker.
rotation | Number | Set rotation angle.
visible | Boolean | Set false if you want to hide.
zIndex | Number | Specify the zIndex.

```js
map.addMarker({
  'position': GOOGLE,
  'title': "Hello GoogleMap for Cordova!"
});
```
![marker0](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker0.png)


###Show InfoWindow
Typically, an infoWindow is shown when you click a marker.
To show the infoWindow of the marker programmatically, call the marker.showInfoWindow() method.

```js
marker.showInfoWindow();
```

###Add a marker with multiple line
The Phonegap-GoogleMaps-Plugin accepts the strings which include multiple line.
```js
map.addMarker({
  'position': GOOGLE_NY,
  'title': ["Hello Google Map", "for", "Cordova!"].join("\n"),
  'snippet': "This plugin is awesome!"
}, function(marker) {
  marker.showInfoWindow();
});
```
![marker3](https://raw2.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker3.png)

###callback
The **map.addMarker()** method takes a callback function as the second argument.
The callback function is involved when the marker is created on the map.
You can get the instance of the marker from the argument of the callback function.
```js
map.addMarker({
  'position': STATUE_OF_LIBERTY,
  'title': "Statue of Liberty"
}, function(marker) {
  marker.showInfoWindow();
});
```
![marker1](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker1.png)

###Simple Icon
In the most basic case, an icon can simply indicate an image to use instead of the default Google Maps pushpin icon. To specify such an icon, set the marker's icon property to the URL of an image. The Google Maps API will size the icon automatically.
```js
map.addMarker({
  'position': GOOGLE_TOKYO,
  'title': 'Google Tokyo!'
  'icon': 'www/images/google_tokyo_icon.png'
});
```
![marker2](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker2.png)

###Scaled Icon
You may want to specify scale of the icon to emphasize the marker.
You can specify the scale size to the marker's icon property using object literals.
The icon object literal supports only "url" and "size" properties currently. 
```js
map.addMarker({
  'position': GOOGLE_TOKYO,
  'title': 'Google Tokyo!',
  'icon': {
    'url': 'www/images/google_tokyo_icon.png',
    'size': {
      'width': 74,
      'height': 126
    }
  }
});
```
![marker2b](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker2b.png)

###Base64 Encoded Icon
The marker's icon and title properties accept base64 encoded image strings.
You can generate the base64 encoded strings using HTML5's Canvas object.
This means you are able to create marker image programmatically.
```js
var canvas = document.getElementById("canvas");
map.addMarker({
  'position': GOOGLE_TOKYO,
  'title': canvas.toDataURL(),
  'icon': "data:image/png;base64,iVBORw0KGgoA...",
}, function(marker) {
  marker.showInfoWindow();
});
```
![marker_base64](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker_base64.png)

###Remove the marker
To remove a marker from the map, call the remove() method.

```js
marker.remove();
```


###Click a marker
When you click a marker, a MARKER_CLICK event will be propagated to the marker. 
```js
const GOOGLE_SYDNEY = new plugin.google.maps.LatLng(-33.867487,151.20699);
map.addMarker({
  'position': GOOGLE_SYDNEY
}, function(marker) {

  marker.addEventListener(plugin.google.maps.event.MARKER_CLICK, function() {
    alert("Marker is clicked");
  });
});
```

Alternatively you can also specify the click event handler to the map.addMarker()'s markerClick option.
This is useful when you want to run just small code.
```js
map.addMarker({
  'position': GOOGLE_SYDNEY,
  'markerClick': function(marker) {
    marker.showInfoWindow();
  }
});
```


###Click an infoWindow
When you click a marker, an INFO_CLICK event will be propagated to the marker. 
```js
const GOOGLE_SYDNEY = new plugin.google.maps.LatLng(-33.867487,151.20699);
map.addMarker({
  'position': GOOGLE_SYDNEY
}, function(marker) {
  marker.showInfoWindow();

  marker.addEventListener(plugin.google.maps.event.INFO_CLICK, function() {
    alert("InfoWindow is clicked");
  });
});
```

Alternatively you can also specify the click event handler to the map.addMarker()'s infoClick option.
This is useful when you want to run just small code.
```js
map.addMarker({
  'position': GOOGLE_SYDNEY,
  'title': "Google Sydney",
  'snippet': "click, then remove",
  'markerClick': function(marker) {
    marker.showInfoWindow();
  },
  'infoClick': function(marker) {
    marker.remove();
  }
});
```
![marker_click](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker_click.png)

###Create a marker draggable
To allow users to drag a marker to a different location on the map, set draggable to true in the marker options.
_**Important! Drag starts after long pressed on the marker.**_
```js
const GOOGLE = new plugin.google.maps.LatLng(37.422858, -122.085065);
map.addMarker({
  'position': GOOGLE,
  'draggable': true
});
```
![marker](https://cloud.githubusercontent.com/assets/167831/2723884/d5b0b584-c599-11e3-803b-e35dced2ca26.gif)

Or you can enable with marker.setDraggable(true/false);
```js
map.addMarker({
  'position': GOOGLE
}, function(marker) {
  marker.setDraggable(true);
});
```
![marker_drag](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker-drag.gif)

###Drag Events
The phonegap-googlemaps-plugin fires MARKER_DRAG_START, MARKER_DRAG and MARGER_DRAG_END events when the marker starts drag, during dragging, and ends drag.

```js
map.addMarker({
  'position': GOOGLE,
  'draggable': true
}, function(marker) {
  
  marker.addEventListener(plugin.google.maps.event.MARKER_DRAG_END, function(marker) {
    marker.getPosition(function(latLng) {
      marker.setTitle(latLng.toUrlValue());
      marker.showInfoWindow();
    });
  });
});
```
![marker_drag_end](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker-drag-end.gif)

###Create a flat marker
The flat option of map.addMarker() indicates whether this marker should be flat against the map true or a billboard facing the camera false. If the marker is flat against the map, it will remain stuck to the map as the camera rotates and tilts but will still remain the same size as the camera zooms, unlike a GroundOverlay. If the marker is a billboard, it will always be drawn facing the camera and will rotate and tilt with the camera. The default value is false.
```js
const GOOGLE = new plugin.google.maps.LatLng(37.422858, -122.085065);
map.addMarker({
  'position': GOOGLE,
  'flat': true
});
```
![marker_flat](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/marker-flat.gif)


***
# Marker Class Reference
Method | Return value | Description
----|------|----
getPosition(callback) | void  | Involve the callback function with the marker location.
isVisible() | Boolean  | Return true if the marker is visible
setVisible(Boolean) | void  | Set false if you want to hide the marker.
getHashCode() | String  | Return the marker hash code.
remove() | void  | Remove the marker completely.
setOpacity(alpha) | void  | Change the marker opacity.
getOpacity() | Number  | Return the marker opacity.
setIconAnchor(x, y) | void  | Change the info window anchor. This defaults to 50% from the left of the image and at the bottom of the image.
setInfoWindowAnchor(x, y) | void  | Change the info window anchor. This defaults to 50% from the left of the image and at the top of the image.
setDraggable(Boolean) | void  | Set true if you allows all users to drag the marker.
isDraggable() | Boolean  | Return true if the marker drag is enabled.
setFlat(Boolean) | void  | Set true if you want to be flat marker.
setIcon(String) | void  | Change icon url.
setTitle(String) | void  | Change title of the infoWindow.
getTitle() | String  | Return the title strings.
setSnippet(String) | void  | Change snippet of the infoWindow.
getSnippet() | String  | Return the snippet strings.
setRotation(Number) | void  | Set the marker rotation angle.
getRotation() | Number  | Return the marker rotation angle.
showInfoWindow() | Number  | Show the infoWindow of the marker.
hideInfoWindow() | Number  | Hide the infoWindow of the marker.
setPosition([LatLng](./LatLng)) | void  | Set the marker position.
getPosition(callback) | Number  | Return the marker position.
