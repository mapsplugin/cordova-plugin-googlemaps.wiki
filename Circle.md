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
