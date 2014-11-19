In order to publish your App with this plugin on Google Play Store, you need to prepare your keystore file for your Android App.

Important thing is sign with `SHA1withRSA` not `SHA256withRSA`.

###1. Generate your keystore
Execute the below command.
Replace `<keystore file path>` and `<alias name>`.
```
$> keytool -genkey -v -keyalg RSA -keystore <keystore file path> -alias <alias name> -sigalg SHA1withRSA
```

###2. Confirm the keystore
After generating the keystore file, confirm your file.
```
$> keytool -list -v -keystore <keystore file path> -alias <alias name>
```
![](https://googledrive.com/host/0B1ECfqTCcLE8WWxFMjJzVW1Rd1k/sign.png)

![](https://googledrive.com/host/0B1ECfqTCcLE8WWxFMjJzVW1Rd1k/sign_fail.png)