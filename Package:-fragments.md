# BundlesFragment
Fragment where you can see which bundles are available and where the user can start/stop/install/delete bundles on the celix framework. When the framework is not running yet you can check the bundles you want to start when the framework starts.

# ConsoleFragment
Fragment where the console is and the output of bundles are written to. Uses the LogCatReader and writes the logdata to an editText. If the editText has more than 10000 characters after appending it will be cut into half. This is because appending to a editText with a lot text can cause a lot of frame drops. There's also a start/stop button to start the celix framework.