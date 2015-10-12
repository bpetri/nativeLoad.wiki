# Jni folder

## Armeabi & Armeabi-v7a folder
Contains the prebuilt shared libraries used (celix utils, celix framework and curl)
The application automatically chooses the build abi (armeabi or armeabi v7a) which the phone uses. The correct folder will be used for the build abi. Both directories contain the same files, armeabi-v7a is optimized for v7a architecture. (in Android.mk is specified that it uses the (TARGET_ARCH_ABI)/foo.so library)
## Include
The include files needed for the .so files in the armeabi and armeabi-v7a folders.
## Android.mk
Prepares prebuilt libraries for jni, points to the .so and include files.  
Also specifies the parameters how to build the jni part and which prebuilt shared / prebuilt static libraries are needed for it. The $(TARGET_ARCH_ABI) is a wildcard used for pointing to the build abi directory. Android decides which build abi is supported and which one it should use. Then the wildcard will be filled in by this chosen abi on runtime.  
[Official Android documentation](https://developer.android.com/ndk/guides/android_mk.html)
## Application.mk
APP_ABI tells the application for which ABI's to build it.  
[Official Android documentation](https://developer.android.com/ndk/guides/application_mk.html)
## jni_part.c
This is C code which has callbacks to java code (JNICommunicator).  
There is also a logger started in the onload which redirects stdio to logcat.  
This code is mainly used to communicate with [Apache celix](https://celix.apache.org/) to start/stop and install/delete/run/stop bundles.  
The confirm...(...) methods in this file will attach to the java environment and execute the callback methods.