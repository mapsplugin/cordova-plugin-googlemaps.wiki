If you want to send a pull request, please use the `dev` branch instead of the `master`.

I have been developing on the `dev` branch, which has many files that not included on the `master` branch such as platforms directory.
If you send a pull request then merge into the `dev` branch, it's going to be broken.
I know it's not better way to use the git repository in general, but this way is suite for me.

Don't make a pull request on the `master` branch.

----

You can find the `DevApp.xcodeproj` under the `platforms/ios` directory for iOS development, and you can import to the eclipse under the `platforms/android` directory for Android.
These directories have all files included that need to development and run the code.