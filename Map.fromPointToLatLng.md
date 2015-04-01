The `fromPointToLatLng` method converts a screen location that pixel-distance from the top-left of the map div to a geographical coordinate (LatLng).

###Description
The `fromPointToLatLng` method returns a screen location that corresponds to a geographical coordinate (LatLng).
The screen location is in screen pixels (not display pixels) relative to the top-left of the map div (not of the whole screen or window / body size).

###Parameters
```js
fromPointToLatLng([x,y], function(LatLng) {})
```
The first parameter is checked to see if it's a dom element. If it is not a dom element it will be treated as map initialization options and the second value will be ignored. If it is a dom element it will be used and the params parameter will be set as map initialization options.

###Code
```js

```
