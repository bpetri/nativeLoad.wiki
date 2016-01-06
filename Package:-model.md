# BundleStatus
This is a enum containing all possible statuses a bundle can have. Can also be the status of Celix.

# Model
All the data is stored inside this model. This model uses the singleton pattern, so there is only one instance of this model. This model can be accessed from everywhere in the application by calling Model.getInstance() method.The model contains a list of all bundles and a config object. It also has methods to move bundles from asset folder to storage and getters/setters.