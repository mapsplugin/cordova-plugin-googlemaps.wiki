I need action to close the map after do something, so if user open map and tap long click then show marker, when click on marker i will get address and close map .
this feature not added to google map plugin.


i need to be able to close the map window with out make user to click on close ;
thanks    

------

From @wf9a5m75:

**This page will be deleted after [@montaserfzy](https://github.com/montaserfzy) confirmed or leave one day.**

```js

map.on(plugin.google.maps.event.MAP_READY, function() {
  map.on(plugin.google.maps.event.MAP_LONG_CLICK, function(latLng) {
    plugin.google.maps.geocoder.geocode({
       position: latLng
    }, function(results) {
       if (results.length > 0) {

         var address = [
           result.subThoroughfare || "",
           result.thoroughfare || "",
           result.locality || "",
           result.adminArea || "",
           result.postalCode || "",
           result.country || ""].join(", ");

         map.addMarker({
           position: latLng,
           title: address
         }, function(marker) {
           marker.showInfoWindow();
         });
       }
    });
    
  });

});

```