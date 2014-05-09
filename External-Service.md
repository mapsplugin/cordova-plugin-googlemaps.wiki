###External Service
The plugin does not implement some features, such as navigation, but the external applications have one.
In this case, you can launch the external application.

## Navigation
The launchNavigation method launches the Google Maps app.
If Google Maps app is not available in iOS, Apple Maps app is launched.
You can just pass `from` and `to` parameters.
```js
plugin.google.maps.external.launchNavigation({
  "from": "Tokyo, Japan",
  "to": "Kyoto, Japan"
});
```
![image](https://raw.githubusercontent.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/direction.gif)

***
# Class Reference
Method | Return value | Description
----|------|----
launchNavigation() | void  | Launch the external navigation app.