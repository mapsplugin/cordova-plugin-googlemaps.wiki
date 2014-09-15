Display the map as full screen.

###Description
The map is displayed as full screen with the footer.
The footer has the "close" button and the "Legal Notifications" button.
The `MAP_CLOSE` event raises when the map dialog is closed.

The [Map.setVisible()](./Map.setVisible()) method is ignored when the map is full screen.

If you call the `Map.showDialog()` from the embedded map, the map goes back to the same position when the dialog is closed.

-----

###code
```js
document.addEventListener('deviceready', function() {
  // reate a map instance
  var map = plugin.google.maps.Map.getMap();
  
  // Waiting for the MAP_READY event
  map.addEventListener(plugin.google.maps.event.MAP_READY, onMapInit);
}, false);
 
function onMapInit(map) {
  
  // Show the map dialog when the button is clicked.
  var button = document.getElementById("button");
  button.addEventListener("click", function() {
    
    map.showDialog();
    
  }, false);
  
  // The MAP_CLOSE event will be fired when the map dialog is closed.
  map.addEventListener(plugin.google.maps.event.MAP_CLOSE, function() {
    
    alert("The map dialog is closed");
    
  });
}
```
![img](https://camo.githubusercontent.com/102609610769997228cbecf3213e71e3ded8178d/68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f77663961356d37352f70686f6e656761702d676f6f676c656d6170732d706c7567696e2f496d616765732f736e69707065742f6d61705f636c6f73652e676966)
