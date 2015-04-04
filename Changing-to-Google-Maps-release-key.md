# Android

When it comes to releasing your app, you need to change the Google maps API key to the release Key otherwise you will get a blank map. These instructions apply to Cordova apps.

You can see the instructions on generating the release keys [here on StackOverflow](http://stackoverflow.com/questions/10386770/generating-google-map-release-api-key)

After getting your Google maps release key you need to change it in the _Android.json_ file in the _plugins_ directory. If you don't change it there, your Android Manifest will keep being overwritten with the debug key you used to install the plugin. 

If your manifest file keeps getting overwritten with the debug key, you can use this command to search for places your Google Maps debug key was stored.

`grep -rnw 'directory' -e 'YOUR_GOOGLE_MAPS_KEY'`

directory would be your current directory, './'

Good luck.