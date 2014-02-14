###Add a circle
The **map.addCiecle()** method takes a single Circle options object literal, specifying the initial properties of the circle.

The following fields are available when constructing a circle:

Field Name | Type | Description
----|------|----
url | String | The url of the image
circle | [LatLng](./LatLng) | The center position of the circle.
visible | Boolean | false if you want to hide the ground overlay.
radius | Number | Specify the radius of the circle in meter.
strokeColor | String | Specify the border color of the circle. You can specify the [HTML colors](http://www.w3schools.com/html/html_colors.asp)
strokeWidth | Number | The width of border.
fillColor | String | Specify the inside color of the circle. You can specify the [HTML colors](http://www.w3schools.com/html/html_colors.asp)
visible | Boolean | Set false if you want to hide the ground overlay.
zIndex | Number | Specify the zIndex.

```js
map.addCircle({
  'center': GOOGLE,
  'radius': 300,
  'strokeColor' : '#AA00FF',
  'strokeWidth': 5,
  'fillColor' : '#880000'
});
```
![image](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/overlays.png)

###callback
The **map.addCircle()** method takes a callback function as the second argument.
The callback function is involved when the circle is created on the map.
You can get the instance of the circle from the argument of the callback function.
```js
map.addCircle({
  'center': GOOGLE,
  'radius': 300,
  'strokeColor' : '#AA00FF',
  'strokeWidth': 5,
  'fillColor' : '#880000'
}, function(circle) {

  setTimeout(function() {
    circle.setRadius(600);
  }, 3000);
});
```

###Remove the circle
To remove a circle from the map, call the remove() method.

```js
circle.remove();
```

***
# Circle Class Reference
Method | Return value | Description
----|------|----
getCenter() | LatLng  | Return the center position.
getRadius() | Number  | Return the raidus.
getStrokeColor() | String  | Return the stroke color.
getVisible() | Boolean  | Return true if the circle is visible.
getZIndex() | Boolean  | Return zIndex.
remove() | void | Remove the circle.
setCenter([LatLng](./LatLng)) | void | Set the center position.
setFillColor(String) | void | Set the fill color.
setStrokeColor(String) | void | Set the border color.
setStrokeWidth(Number) | void | Set the border width.
setVisible(Boolean) | void | Set false if you want to hide.
setZIndex(Number) | void | Set the zIndex.
setRadius(Number) | void | Set the radius in meter.