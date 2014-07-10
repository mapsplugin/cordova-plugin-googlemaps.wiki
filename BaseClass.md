Base class of [

The BaseClass constructor is guaranteed to be an empty function, and so you may inherit from BaseClass by simply writing MySubclass.prototype = new plugin.google.maps.BaseClass();. Unless otherwise noted, this is not true of other classes in the API, and inheriting from other classes in the API is not supported.

###Example
```js
var MyClass = function() {
  plugin.google.maps.BaseClass.apply(this);
};
MyClass.prototype = new plugin.google.maps.BaseClass();
```
```js
var myObject = new MyClass();
myObject.addEventListener("BUTTON_CLICK", function(buttonId) {
  alert("BUTTON_CLICK: " + buttonId);
});
```
```js
var button = document.getElementById("button");
button.addEventListener("click", function() {
  myObject.trigger("BUTTON_CLICK", button.id);
});
```

# Base Class Reference
Property | Return value | Description
----|------|----
addListener(eventName:string, handler:Function) | void | Adds the given listener function to the given event name.
get(key:string) | * | Gets a value.
set(key:string, value:*) | void | Sets a value.
removeEventListener(eventName?:string, callback?:function) | void | Remove the event listener. If you omit both parameters, all event listeners that added to the object are removed.
on(eventName:string, handler:Function) | void | Alias of addListener.
off(eventName?:string, callback?:function) | void | Alias of removeEventListener.

