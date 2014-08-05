###Add a KmlOverlay
The **map.addKmlOverlay()** method takes a single overlay options object literal, specifying the initial properties of the kml overlay.

The plugin implements only markers, polylines and polygons in version 1.0.6.

The following fields are available when constructing a ground overlay:

Field Name | Type | Description
----|------|----
url | String | The url of the kml file (file path or network url)

```js

map.addKmlOverlay({
  'url': "www/polygon.kml"
}, function(kmlOverlay) {
  kmlOverlay.on(plugin.google.maps.event.OVERLAY_CLICK, function(overlay, latLng) {
    if (overlay.type == "Polygon") {
      overlay.setFillColor("red");
    }
  });
});
```
![image](https://googledrive.com/host/0B1ECfqTCcLE8MU1CbUtNVUs3TEE/kml-polygon.gif)

[Example code](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/tree/master/example/addKmlOverlay)

[Example apk](https://googledrive.com/host/0B1ECfqTCcLE8TXlUQUJXMmJpNGs/kml.apk)
***
# KmlOverlay Class Reference
Method | Return value | Description
----|------|----
remove() | void  | Remove the kml overlay.