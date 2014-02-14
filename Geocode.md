###Geocoding
This plugin supports geocoding. You can convert address or landscape names to latitude and longitude.
In Android, this plugin uses Google Play Services feature, while in iOS this plugin uses iOS feature (not Google).
```js
var request = {
  'address': "Kyoto, Japan"
};
map.geocode(request, function(results) {
  if (results.length) {
    map.showDialog();
    var result = results[0];
    var position = result.position; 
    
    map.addMarker({
      'position': position
    });
  } else {
    alert("Not found");
  }
});
```
![geocoding](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/geocoding.png)


###Reverse geocoding
This plugin also supports reverse geocoding. 
In Android, this plugin uses Google Play Services feature, while in iOS this plugin uses iOS feature (not Google).
```js
var request = {
  'position': GOOGLE
};
map.geocode(request, function(results) {
  if (results.length) {
    var result = results[0];
    var position = result.position; 
    var address = [
      result.subThoroughfare || "",
      result.thoroughfare || "",
      result.locality || "",
      result.adminArea || "",
      result.postalCode || "",
      result.country || ""].join(", ");
    
    map.addMarker({
      'position': position,
      'title':  address
    });
  } else {
    alert("Not found");
  }
});
```
![reverse_geocoding](https://raw.github.com/wf9a5m75/phonegap-googlemaps-plugin/Images/screencapture/reverse_geocoding.png)
