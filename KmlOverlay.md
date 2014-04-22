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
  map.showDialog();
});
```
![image](https://raw.githubusercontent.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/kml-polygon.gif)

[Example code](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/tree/master/example/addKmlOverlay)

[Example apk](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/raw/Images/examples/kml.apk)
***
# KmlOverlay Class Reference
Method | Return value | Description
----|------|----
remove() | void  | Remove the kml overlay.