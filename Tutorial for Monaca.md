![Monaca](http://monaca.mobi/0513-images/logo.png) is a cloud development platform for PhoneGap / Apache Cordova.
This page explains how to build your app with this plugin on [Monaca](http://monaca.mobi/en/).

###1. Apply for Monaca
In order to use this plugin, you need to apply to the [**professional plan**](https://monaca.mobi/en/pricing).
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/plan.png)

###2. Add a project
Create a new project. For the test I selected the Minimum Template.
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/addProject.png)

###3. Download the plugins
Download this plugin and the dependenced plugins from Github.

* common
  * [phonegap-googlemaps-plugin.zip](https://github.com/wf9a5m75/phonegap-googlemaps-plugin/archive/master.zip)
  * [phonegap-http-request.zip](https://github.com/wf9a5m75/phonegap-http-request/archive/master.zip)
* Android
  * [google-play-services.zip](https://github.com/MobileChromeApps/google-play-services/archive/master.zip)
  * [cordova-plugin-android-support-v4.zip](https://github.com/MobileChromeApps/cordova-plugin-android-support-v4/archive/master.zip)
* iOS
  * [googlemaps-ios-sdk-for-phonegap.zip](https://github.com/wf9a5m75/googlemaps-ios-sdk-for-phonegap/archive/master.zip)

###4. Import the zip files to the monaca
Open the *Manage Cordova Plugins* page from the menu `Config > Manage Cordova Plugin...`

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/menu-cordova-plugin.png)

Then import the zip files.
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/plugin_uploaded.png)

###5. Download the KeyStore file

Export the KeyStore file from the menu `Config > Android KeyStore Settings...`
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/export_signature.png)

Open your Terminal software or Command prompt, then type the below:
```bash
keytool -list -v -keystore (KeyStore file) -alias android -storepass android -keypass android
```
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/android_keystore.png)

###6. Upload the Developer and Distribution Certifications

In order to install your app on iOS, you need to upload the certification files.
Go to the page from the menu `Configs > iOS Build Settings...`

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/ios_certificate.png)


###7. Register your app package name and SHA-1 signature
Visit to [Google APIs Console](https://code.google.com/apis/console), then turn on *Google Maps Android API v2* and *Google Maps SDK for iOS*.
![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/api_key.png)

###8. Edit the plugin.xml
In order to install the plugin with API keys, you need to modify the `plugin.xml` of this plugin.
You need to modify the below points:
* Remove `<preference name="API_KEY_FOR_ANDROID" />`
* Replace `$API_KEY_FOR_ANDROID` with your Google APIs key (Obtained at step 7)
* Remove `<preference name="API_KEY_FOR_IOS" />`
* Replace `$API_KEY_FOR_IOS` with your Google APIs key (Obtained at step 7)

![](https://googledrive.com/host/0B1ECfqTCcLE8SkNKNnJNS1BEQk0/plugin_xml.png)