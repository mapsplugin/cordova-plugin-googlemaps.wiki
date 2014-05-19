Return the license text of the Google Maps SDK.

###Description
Returns the open source software license information for Google Maps Android API v2 and Google Maps SDK for iOS.

If you use this plugin in your application, you **MUST** include the license attribution text as part of a **"Legal Notices"** section in your application. Including legal notices as an independent menu item, or as part of an "About" menu item, is recommended.
This is requirement by [Google Maps Android API v2](https://developers.google.com/maps/documentation/android/intro#attribution_requirements) and [Google Maps SDK for iOS](https://developers.google.com/maps/documentation/ios/intro#attribution_requirements)

-----

###code
```js
var button = document.getElementById("button");
button.addEventListener("click", function() {

  map.getLicenseInfo(function(txt) {
    var div = document.getElementById("licenseView");
    div.innerText = div;
  });

  
});
```