phonegap-googlemaps-plugin has several benefits. Let's take a look briefly.

---
### similar code
phonegap-googlemaps-plugin provides JavaScript API, which kind of similar with Google Maps JavaScript API v3.
For example, initialize a map with a location:

**Google Maps JavaScript API v3**
```js
var map = new google.maps.Map(mapDiv);
var GOOGLE = new google.maps.LatLng(37.422858, -122.085065);
map.setCenter(GOOGLE);
```

**phonegap-googlemaps-plugin**
```js
var GOOGLE = new plugin.google.maps.LatLng(37.422858, -122.085065);
var map = plugin.google.maps.Map.getMap(mapDiv);
map.addEventListener(plugin.google.maps.event.MAP_READY, function() {
  map.setCenter(GOOGLE);
});
```

---
### Simple code to use
#### Basic usage
If you want to display the specific location and zoom, you just pass the location to the camera.
```js
map.animateCamera({
  target: new plugin.google.maps.LatLng(37.422858, -122.085065),
  zoom: 15
}, function() {
  console.log("The animation is done.");
});
```
![img](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/animateCamera.gif)

#### Fit to bounds
If you want to show the specific bounds, you just pass an array of LatLng or an instance of LatLngBounds class.
```js
var GORYOKAKU_POINTS = [
  new plugin.google.maps.LatLng(41.79883, 140.75675),
  new plugin.google.maps.LatLng(41.799240000000005, 140.75875000000002),
  new plugin.google.maps.LatLng(41.797650000000004, 140.75905),
  new plugin.google.maps.LatLng(41.79637, 140.76018000000002),
  new plugin.google.maps.LatLng(41.79567, 140.75845),
  new plugin.google.maps.LatLng(41.794470000000004, 140.75714000000002),
  new plugin.google.maps.LatLng(41.795010000000005, 140.75611),
  new plugin.google.maps.LatLng(41.79477000000001, 140.75484),
  new plugin.google.maps.LatLng(41.79576, 140.75475),
  new plugin.google.maps.LatLng(41.796150000000004, 140.75364000000002),
  new plugin.google.maps.LatLng(41.79744, 140.75454000000002),
  new plugin.google.maps.LatLng(41.79909000000001, 140.75465),
  new plugin.google.maps.LatLng(41.79883, 140.75673)
];
map.animateCamera({
  'target': GORYOKAKU_POINTS
});
```
![img](https://camo.githubusercontent.com/b4907eece38f3dc40ec921124f73aff8cd818ce1/68747470733a2f2f726177322e6769746875622e636f6d2f77663961356d37352f70686f6e656761702d676f6f676c656d6170732d706c7567696e2f496d616765732f73637265656e636170747572652f706f6c79676f6e2e706e67)

---

### original features
Also phonegap-googlemaps-plugin has some original features:

[Multiple lines in InfoWindow](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki/Marker#add-a-marker-with-multiple-line)<br>
![img](https://camo.githubusercontent.com/224b16562b52625f3d06e15cc4e7a28701f77b4e/68747470733a2f2f676f6f676c6564726976652e636f6d2f686f73742f304231454366715443634c45384c557855576d6873516d67785656552f6d61726b6572312e676966)

[styling InfoWindow](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki/Marker#text-styling)<br>
![img](https://camo.githubusercontent.com/659522346d1eca29f2463de9e2e02f1703666f5f/68747470733a2f2f676f6f676c6564726976652e636f6d2f686f73742f304231454366715443634c45384c557855576d6873516d67785656552f6d61726b65725f746578745f7374796c696e672e706e67)

[Base64 icon and title for Marker](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki/Marker#base64-encoded-icon)<br>
![img](https://camo.githubusercontent.com/ee2658fe6364bd3d45642bfaab441124cf935d5e/68747470733a2f2f676f6f676c6564726976652e636f6d2f686f73742f304231454366715443634c45384c557855576d6873516d67785656552f6d61726b6572352e676966)

[loading KML file](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/wiki/KmlOverlay)<br>
![img](https://raw.githubusercontent.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/kml-polygon.gif)

---

### Fuss-free
phonegap-googlemaps-plugin takes care the all of things to use Google Maps mobile SDKs (as much as possible).
You don't need to worry about events, caching the icon image, remove the object, something like that.
And most features works the same behavior with the same code on Android and iOS. <br>
![img](https://camo.githubusercontent.com/f077472201d005567ce5e32162fb9afca6ee86cd/68747470733a2f2f676f6f676c6564726976652e636f6d2f686f73742f304231454366715443634c45385a565131646a6c574e5468495345452f70686f6e656761702d676f6f676c656d6170732d706c7567696e5f736d616c6c2e706e67)