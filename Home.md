#Quick Start


1. Download the latest release [here] (https://github.com/ml-smores/fast/releases).
2. Decompress the file.  It includes sample data for getting you started quickly.
3. Open a terminal and type the following (Note that "++" is needed for specifying the ".conf" file, and input/ is the directory where the ".conf" file resides):  
``` java -jar fast-2.1.1-final.jar ++data/IRT_exp/FAST+IRT1.conf  ```

Congratulations! You just trained a student model (with student and item features) using state of the art technology.

For Getting a quick walk-through, please check our [tutorial slides](http://www.slideshare.net/huangyun/2015edm-featureaware-student-knowledge-tracing-tutorial?related=1) on [2015 EDM SMART tutorial](https://sites.google.com/site/smarttutorialedm2015/).

For knowing more about the configuration variables, you can type:  
``` java -jar fast-2.1.1-final.jar -help ```

# More information
* [[Input Files|Input Files]]
* [[Output Files|Output Files]]
* [[Compiling and Eclipse Setup|Compiling]]
* [[Error Messages|Error Messages]]
* [[Main Changes Among Versions|Main Changes Among Versions]]
* [[Related Work Applying FAST|Related Work Applying FAST]]