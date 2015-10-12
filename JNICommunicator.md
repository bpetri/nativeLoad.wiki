### Communication Android -> C
To communicate with Celix from our application we created two files. We have a class [JNICommunicator](https://github.com/bpetri/nativeLoad/blob/master/app/src/main/java/com/inaetics/demonstrator/JNICommunicator.java) which communicates with [jni_part.c](https://github.com/bpetri/nativeLoad/blob/master/app/src/main/jni/jni_part.c). `jni_part.c` Can start a celix framework and install, start, stop and uninstall bundles when the framework is created. We created JNICommunicator because we want to have the communication at one central place. This way we keep our code clean and we can easily adapt and expand it's functionality.  

***


### Communication C -> Android 
JNICommunicator also has callback functions which `jni_part.c` calls when an event happens i.e. when a bundle has been started or stopped. When a callback function has been called JNICommunicator can do something i.e. set a bundle status to started or stopped.