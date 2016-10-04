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