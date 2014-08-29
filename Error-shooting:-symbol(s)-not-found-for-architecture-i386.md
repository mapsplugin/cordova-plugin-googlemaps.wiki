After installing this plugin for iOS, you might get this error.
```
ld: symbol(s) not found for architecture i386
clang: error: linker command failed with exit code 1 (use -v to see invocation)
Showing first 200 notices only

** BUILD FAILED **
```

I don't know why, but it seems the cordova CLI does not work correctly sometimes.
Open the project with Xcode (under the `platforms/ios/***.xcodeproj`), 
then confirm the installed frameworks.

![img](https://camo.githubusercontent.com/06aeb8dcca8d5fe6a88eac57ae37727fed8e9fc6/68747470733a2f2f7261772e6769746875622e636f6d2f77663961356d37352f70686f6e656761702d676f6f676c656d6170732d706c7567696e2f496d616765732f73637265656e636170747572652f696f732d70726f6a6563742d73657474696e67732e706e67)

If less, try `cordova remove plugin.google.maps` and `cordova add plugin.google.maps` again couple of times.