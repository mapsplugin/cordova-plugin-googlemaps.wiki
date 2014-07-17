Google Maps Javascript API v3 works perfectly in PhoneGap/Cordova,
but the performance is not better when the app uses on mobile network.

### Google Maps Javascript API
Google Maps JavaScript API loads lots of image data for map tile.

For instance, a map tile is a png image that its size is 12.6KB.

![screen shot 2014-07-16 at 10 37 03 pm](https://cloud.githubusercontent.com/assets/167831/3609200/b021765a-0d74-11e4-8bf3-b16f5c77a976.png)

In the below map, the map loads 9 map tiles (= 9 map images) at least.
It means drawing the below map, the browser loads 113.4KB (= 12.6KB * 9).

![screen shot 2014-07-16 at 10 42 35 pm](https://cloud.githubusercontent.com/assets/167831/3609219/2f7ca618-0d75-11e4-96d9-2350db3b635b.png)

You may not feel any inconvenience about the map when you browsing the map using PC browser on your laptop, because the laptop has large memory and faster CPU than the mobile device.

The value of 113.4KB is very heavy data for mobile device.
In generally, the mobile network speed is less than WiFi internet, and small memory and slow CPU than your laptop.
It means loading map tiles takes a few seconds.
If you zoom in the map, the map will load 113.4KB again. 

### Google Maps mobile SDKs
Google provides Google Maps Android API v2 and Google Maps SDK for iOS.
They load only map data for drawing map tiles, then the SDK draws the map.
It's probably less than 12.6KB.

![js_and_sdk](https://cloud.githubusercontent.com/assets/167831/3609503/dab97b2c-0d7b-11e4-8f1a-8bd265d83aac.png)

This is the most different point between Google Maps JavaScript API and Google Maps Mobile SDKs.
Using Google Maps Mobile SDKs bring better performance into your app.