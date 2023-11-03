# dependant packages:
The following python libraries need to be installed in the QGIS python environment:
* 1)Numpy
* 2)Opencv (opencv-python, preferably the GPU version, the CPU version is fine)
* 3)sqlite3
* 4)Pytorch (preferably GPU version, CPU version is fine, including torch, torchvision, torchaudio)
* 5)Typing_extensions
* 6)PIL(Pillow)
* 7)Timm
* 8)Itertools
* 9)Yaml(pyYAML)
* 10)Yacs
* 11)scikit_learn (for sample library cluster analysis)
**Installation method:**
Just enter OSGeo4W Shell environment and use pip command to install the above dependency packages.
# Monitask plugin installation
## Manual Installation
Download the monitask code package, unzip the monitask code directory and copy it to the directory where QGIS places its plugins.
The QGIS plugin directory is located in the python\plugins subdirectory of the user directory. The user directory can be found by going to User Profiles->Open Active Profile Folder under the settings menu of QGIS.

## Installation through the QGIS Plugging Management Window
Open the Plugin Manager window from the QGIS Plugins->Manage and Install Plugins... menu. menu, open the plugin management window, search for the monitask plugin, and install it.