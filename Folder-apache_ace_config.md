#Apache Ace configuration
This page shows you how to configure Apache Ace remotely.

##ace_init.py
###Synopsis
`python ace_init.py [configuration.xml] [path_to_bundle_dir]`
###Description
This python script configures Ace using the given xml and the bundles that are in `[path_to_bundle_dir]`. The script creates artifacts from the bundles, and artifact2features, features, feature2distributions, distributions and distribution2targets from the given xml file. 
###Notes
- You will have to change the script if you want to filter the distribution2target on different tags. 
- In `[path_to_bundle_dir]` there has to be subdirectories which will hold the bundles for different cpu architectures. For example:  
```
|--bundles
   |--armeabi
      |--bundle1.zip
      |--bundle2.zip
   |--armeabi-v7a
      |--bundle1.zip
      |--bundle2.zip
   |--linux-x86_64
      |--bundle1.zip
      |--bundle2.zip
```
- Default ip:port is localhost:8080 but feel free to change that.

##config.xml
Describes which artifact2features, features, feature2distribution, distribution and distribution2targets have to be configured. Is used by ace_init.py.

##bundle-renamer/ziptojar.sh
Small shell script that converts zips to jar so they can be uploaded to Ace. Converts all the zips located in `zips/[cpu_arch]/` to jars and moves those jars to `jars/`. The filename of the jar will be `[symbolic_name]_[cpu_arch].jar