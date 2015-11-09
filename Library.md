# Celix.java
The Celix object class. This class implements the singleton pattern. The object can be retrieved by calling Celix.getInstance(); This class has methods to communicate with the jni_part.c which can communicate with the Celix framework. The jni_part also has callbacks to this Celix object to tell it has changed. The celix class also implements the observable pattern, when being observed it notifies observers when the Log has changed, celix status has been changed or bundles are changed. When bundles are changed it returns a OsgiBundle object which represents the bundle that is changed.

# Config.java
The Config class is used for generating, reading and writing the config.properties used by Apache Celix. There's also a function to retrieve the ip-addres of the phone. There is only one instance of this object. This object is made inside the Model class which is implementing the singleton pattern.

# OsgiBundle.java 
This is a class describing an OSGi bundle. It has the location, id, status and symbolic name. There's also a method to retrieve the filename, which is the last part of the location.

# BundleUpdate
This is a enum which are send to observers when something has changed. Contains values like LOG_CHANGED and CELIX_CHANGED.
