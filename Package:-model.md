# BundleItem
Object to represent a bundle. The object contains a file name and status.

# BundleStatus
This is a enum containing all possible statuses a bundle can have. Can also be the status of Celix.

# Config.java
The Config class is used for generating, reading and writing the config.properties used by Apache Celix. There's also a function to retrieve the ip-addres of the phone. There is only one instance of this object. This object is made inside the Model class which is implementing the singleton pattern.

# Model
All the data is stored inside this model. This model uses the singleton pattern, so there is only one instance of this model. This model can be accessed from everywhere in the application by calling Model.getInstance() method.The model contains a list of all bundles, the jni communicator and a config object.It Has methods to move bundles from asset folder to storage and getters/setters.