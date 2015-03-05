The callback function will be involved with current your location as Location data.

###enableHighAccuracy option
As of v1.2.0, you can specify `enableHighAccuracy` option that attempt to get your location with highest accuracy. 
```js
var opts = {
  enableHighAccuracy: true
};
map.getMyLocation(opts, onSuccess, onError);
```

---
###Code
```js
var option = {
    enableHighAccuracy: true      // Force GPS
};
map.getMyLocation(option, onLocationSuccess, onLocationError);

function onLocationSuccess( result ) {
    alert(JSON.stringify( result, null, 4 ));
}
function onLocationError( error_msg ) {
    alert( error_msg );
}
```
![](https://googledrive.com/host/0B1ECfqTCcLE8R0h6T3dIdWFBOHM/getMyLocation2.png)
