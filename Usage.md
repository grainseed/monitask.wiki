# Active the Plugin
## Activate Monitask Plugin
Go to QGIS Plugins->Manage and Install Plugins... menu to open the plugin management window. menu, open the plugin management window, check the installed Monitask plugin, and the Monitask plugin toolbar will appear in the window, which means the plugin has been activated. If you do not manually check off the plugin before closing QGIS, the Monitask plugin will be activated automatically when you start QGIS again.
When activating the Monitask plug-in, there will be a slight delay due to the need to import the related basic resources, and the length of the delay is related to the performance of the running computer.

## Other QGIS tools
To use the Monutask plug-in, you will need the Snapping Toolbar that comes with QGIS, and you will also need the Digitizing and Advanced Digitizing toolbars to perform the necessary graphic editing operations.

# Basic Settings

When you use Monitask plugin for the first time, you should first enter the settings window and set the following basic information before you can use it normally:

## User Information
Including account name, user name, work role, work organization and work directory of the user.
The working directory must be set as the directory where the user stores the working results, and the collected patch data files will be saved to this directory by default.

## Database for storing the classification system used for labeling
In the Label tab of the General page of the Settings window, set the name and storage path of the database for storing the classification system used for labeling, and fill in the description information about the classification system in the text box below it.
If there is no existing classification system database for the first time, you can fill in the full path name of the database file and click "New" to complete the initialization of the database, and on this basis, you can construct the classification system step by step by creating new annotation types according to the needs while collecting plots.

## Output Layer Settings
In the Output Layer tab of the General page of the Settings window, set the information related to the layer in which the spot acquisition results are stored. These include the name of the storage file (without suffix), the layer name, the name of the layer where the temporary results of change detection are saved (optional) and the file format (the default is GeoPackage format). Also set the minimum upper map area (in pixels) of the collected map spot.
On this basis, set the structure of the attribute table of the output layer as needed, which is realized by setting each attribute item of the attribute table.
Each attribute item needs to set its field name, field type, maximum length (optional, for String type), attribute value external source layer (optional), attribute value external from field (optional), and role of the field.
There are four types of roles for each attribute item, including Labeling, Coding, LabelSystemIdentifying, and Other, where Labeling indicates the type of labeling used in the field to record the plots, and the field is filled with the unique identifier of the corresponding type in the classification system database, which cannot be empty, and Coding indicates the coding, which is filled with the unique identifier of the corresponding type in the classification system database. Coding means the coding of the corresponding type in the database of the classification system, but this coding does not necessarily have a value in the database, so this field can be empty. labelSystemIdentifying means that this field is used to record the identification number of the classification system, so as to distinguish between plots labeled with different classification systems. other means that the field without the above special meaning needs to extract the attribute value through an external data source or needs to be used by an external data source to extract the attribute value or needs to be used by an external data source. other means a field without the above special meaning, which needs to extract attribute values from external data sources or needs to be filled in by the user.

# General Introduction

## Monitask plugin toolbar
![image](https://github.com/grainseed/monitask/assets/12957225/ebda5cd5-6835-4afb-a81d-a56a5ae47949)

### Core Functions
Adopting human-computer interaction, based on the prompts given by the user through mouse clicking on the feature, the system automatically identifies the feature contour, and through the interaction of positive and negative prompts, it realizes the precise adjustment of the feature contour and the optimization of the range line extraction, and completes the efficient acquisition of the feature patches on the basis of this.

### Auxiliary functions of mapping processing
1. Post-processing of map pattern. According to the parameterization settings of different annotation types, it automatically performs post-processing on the recognized map pattern in accordance with the annotation types, including simplification, smoothing and straightening of line nodes.
2. Neighboring patches automatic edge processing. Including the elimination of fragmented patches, adsorption of common edges, merging of similar patches, etc.
3. Auxiliary judgment of mapping labeling type. In the process of map spot acquisition, sensorless accumulates annotation knowledge, on the basis of which it recommends annotation types for users in real time according to the image features covered by the acquired map spots, and gives the recommended results scores to assist in quickly completing the type annotation.
### Peripheral Functions
1. Change detection. Calculate the possibility of changes in the two-phase image frame by frame, and cover the parts with low possibility of changes to narrow the work area for manual interpretation of changes.
2. Extraction of information from external data sources
3. Classification system optimization assistance
4. Consistency check of the resultant plots
## General use process
1. Start QGIS, install and activate the Monitask plug-in, and display the Monitask toolbar.
2. If this is the first time you use QGIS, complete the basic settings.
3. Open the remote sensing image used for information collection.
4. Click the feature identification icon 
![image](https://github.com/grainseed/monitask/assets/12957225/e8477087-006d-4b52-8780-1d4c3cc4b62b)
in the toolbar or press the shortcut key "Q" to enter the state of plot acquisition. On the right side of the window, the labeling information column is displayed.
5. Left mouse button click on the target feature, the system automatically picks up the range of the feature and highlights it, if the range exceeds the target feature, you can right click on the location that does not belong to the feature, if the range does not cover all the target feature, left click on the uncovered location of the feature again, each time you click on it, the system will pick it up again, and so on until you are satisfied with the interaction, click on the icon of 
![image](https://github.com/grainseed/monitask/assets/12957225/ab622930-1b7c-4a7e-874d-829158ed47ed)
 in the toolbar, or input the shortcut key of the keyboard E (not case sensitive), the system enters the state of waiting for the user to determine the type of labeling;
6. In the right side of the labeling system (Label System) window, the display of classification labels and waiting time, waiting for the user to select the classification label. Double-click the target type, you can complete the type of labeling and generate plots. If there is no suitable label in both the upper and lower lists, you can enter a new label name at Tile and click the New Label button to create a new label.
The new label will appear in the label list, double-click on the label to complete the type annotation of the just-submitted plots and generate plots.
If the new label type is a subclass of another type, you can enter the ID of the parent label in SuperID and click the Apply Changes button.
Each label type can be specified to perform graphical post-processing operations, the default includes SimplifyPreserveTopology, the user can also choose other post-processing operations. For example, for a house type patch, which generally needs to be flattened, Orthogonalize should be added, and for a wide road, Smooth should be added in addition to Orthogonalize. the order of the post-processing operations also has an effect on the results of the processing.
# Input/Output Related Settings
## Input Settings
When activating the feature picker, the current window should have an image layer, otherwise it cannot be activated.
When activating the Change Detection function, two or more image layers should be in the current window, otherwise it cannot be activated.
When there are multiple layers of images available, select the working layer to be used for the settings via the Label System window on the right.
## Output settings
See the description of the output layer settings in Basic Settings.

# Segmentation-related parameter settings

## Feature Extent Pickup and Adjustment
Follow the general operation procedure to pick up the feature range and outline the plot and type labeling. If you cannot reach the desired state after several mouse clicks and inputting prompts, you can choose to do the following:
1. Click the icon 
![image](https://github.com/grainseed/monitask/assets/12957225/3bd5a574-cbfe-4a1a-a5b8-3b94e8a47dcc)
in the toolbar, or enter the keyboard shortcut ESC to cancel the current pickup operation and start from a new one;
2. Click the icon 
![image](https://github.com/grainseed/monitask/assets/12957225/b6b104bb-4b53-459b-9d65-6d9e213584b8)
 in the toolbar,, or keyboard input shortcut key C, back to the previous step results. Note that you can't revert to the state before backtracking after backtracking, you can click again to input new cue point information, there is no limit to the number of backtracking steps;
3. Click the icon 
![image](https://github.com/grainseed/monitask/assets/12957225/2bfdcaf3-e1ee-47cd-9f51-a674cceaa989)
in the toolbar, or keyboard input shortcut key 1, to expand the range of the current picked up feature by one circle;
4. Click the icon 
![image](https://github.com/grainseed/monitask/assets/12957225/685f1927-8a22-41d1-919d-ded3899f42e9)
in the toolbar or input the shortcut key 2 to shrink the range of the currently picked up feature by one circle;
## Parameter Settings Related to Parcel Picking
1. Parameter settings for feature range pickup boundary adjustment. The scaling operation of the pickup range mentioned above can be repeated, and the two operations of shrinking and expanding can also be repeated crosswise, and the size of shrinking or expanding one circle for each operation can be set in the Mask Related tab on the Advanced page of the Setup window, involving Dialat Pixels Each Setp, Erode Pixels Each Step and Default Expanding Pixels three parameters, you can adjust the test results to determine the appropriate value. In general, the system default settings can be used.
2. Feature Pickup Range Highlight Color Settings. After the user inputs the cue point information, the system automatically picks up the target feature range and displays the result in the specified color and transparency. The color and transparency can be set in Mask Color and Mask Layer Opacity in the Mask Related tab of the Advanced page of the Setup window.
3. After the feature pickup range is completed and submitted by pressing the E key or the toolbar icon, the system will automatically outline the spot vector boundary and perform post-processing in accordance with the settings of the annotation type, which mainly includes three types of processing: simplify, smooth, and orthogonalize, and the parameters dependent on these processes can be adjusted to meet the user's individual needs. The parameters that are dependent on these processes can be adjusted to meet the user's individual needs. The settings can be made in the Geometry Shape Refine tab on the Advanced page of the Setup window. In general, the system default settings are sufficient.
4. Feature pickup is based on the working image for range recognition, which involves choosing whether to use the original resolution of the image or the current display resolution. Since you can only operate on images within a range of 1024*1024 pixels at a time (this range is called the workspace), the geospatial extent of the workspace will be different when using different resolutions. The finer the resolution, the smaller the geographic area covered by the workspace, and the coarser the resolution, the larger the geographic area covered by the workspace. The system defaults to the current display resolution, but this can be set in the Resolutions tab of the General page of the Settings window. If Native Resolution is selected, the geographic area covered by the workspace will not change as the image in the display window is scaled.
5. After the plot is outlined, the system will automatically complete the edge processing with the existing plot. The edging process involves the setting of the node overlap threshold (if the distance between two nodes is less than this value, they will be automatically adsorbed to the same node). This setting adopts the result of QGIS Snapping Options, and the default setting is 5 pixels.

# Settings about Labeling or Classification System
## Label System window
The operations for spot type labeling are performed in the Label System window on the right side after the feature pickup state is activated. The window area consists of a working layer information area, a list of recommended types, a list of labeling types, labeling type properties, and other partitions.
1. The working layer information area is used to specify the base map image used for the current acquisition of the feature patch, the pre-temporal phase image (valid only when the change detection state is activated) and the vector layer in which the results of the patch are saved.
2. The Annotation Types list displays all available annotation types contained in the database of the currently used classification system.
3. The list of recommended types shows the annotation types recommended by the system whose image features are similar to the image features of the just submitted patch. Only types whose degree of similarity is within the range set above the list are displayed in this list. If the degree of similarity is higher than the greater of the set values, the system automatically selects the type with the greatest degree of similarity to annotate the current patch, otherwise it waits for the user to select the target type by double-clicking in the Recommended list or Full set list.
4. Attribute area of the labeled type shows the detailed attributes of the selected type in the list on the left, you can modify the attributes in the area again, and the modification should be submitted to take effect through the apply changes button.
## Labeling operation
After the feature is picked up and submitted by pressing the E button, the system waits for the user to annotate the type of the feature. If the database of classification system used for labeling is established for the first time and contains fewer categories, and there are fewer feature patches based on this collection, the recommended list may not appear or there may be fewer candidate types, at this time, it is necessary to select the type from the full list, and if there is no such type in the full list, a new type label can be created.

## New Label
Input the name of the type in the title item of the label type attribute area, click "New Label" to complete the new type, the new type will appear in the full set list on the left, and is selected by default, at this time, you can modify other attributes. If the class is the lower class of other classes, you can fill in the ID of the upper class in SuperID; in addition, you can define the code of the class, fill in the Label Code item; define or describe the class in Description; select the shaping operation applicable to the class in the Geometry Shaping Operation List, and press Input Picture Description to add it to the following list, forming the operation set of the class. The set of operations for the post-processing of the image spot. Note that the order of the operations back affects the post-processing effect, you can delete and re-add to adjust the order or add or subtract operations.

## Label system maintenance
Labeling types should have a certain degree of systematic, can be modified by editing the type system to do a certain degree of adjustment. However, it is best to establish the main framework of the classification system in advance at the beginning of the work, the work process can be adjusted locally according to the actual situation. The classification system can be optimized

## Attribute modification of labeled parcels
If you find that the type of the labeled parcels is wrong and needs to be modified, you should first select the vector map class layer, switch to the editable state, select the parcels, and then double-click the target label in the label list again to complete the modification.

# Advanced Operations
## Change Detection
Clicking on the toolbar icon 
![image](https://github.com/grainseed/monitask/assets/12957225/9a73f1e2-19e0-419e-ac7e-0fc32ea7a9f9)
 makes the change detection active. In this state, as the display range of the image window changes, the similarity between the two image phases will be automatically chunked to calculate the similarity between the two phases and displayed in the cd_results layer, with areas of lower similarity being more transparent, indicating that there is a greater likelihood of a change occurring, making it easier for the user to detect the actual change.
This feature is currently experimental and is for reference use only. At present, it cannot effectively exclude seasonal changes in vegetation and changes in image characteristics of buildings due to light direction, etc. It will be gradually improved.

## Label or Classification system optimization
Click the Label Check icon 
![image](https://github.com/grainseed/monitask/assets/12957225/afc00aae-6f1b-4ef8-8ce1-eec8c35ee832)
on the toolbar to display the Label Check window on the right side of the screen. In this state, when you select the collected patch, the upper part of the Label Check window will display the information of the labeling type of the patch and intercept the image blocks within the core range of the patch, which is convenient for the subsequent cross-referencing and checking.
There are three types of analysis operations listed in the drop-down combo box under the image block, corresponding to "Same Object Different Spectrum", "Same Spectrum Different Objects" and "Similar Cluster Analysis".
1. The "homogeneous" refers to the maps that have the same labeling type as the currently selected map, but the image features are different.
2. "Same Spectrum, Different Objects" refers to the plots that have similar image characteristics with the currently selected plots, but with different labeling types.
3. "Similar Cluster Analysis", refers to the cluster analysis of plots with the same labeling type as the current plots based on image features, to explore whether the labeling type needs to be divided to a finer degree in order to establish the lower class.

Select the analysis to be performed, click the Run button, and the results will be listed in the list at the bottom of the window.
1. The results of the "Similarities and Differences" analysis show all similar plots with similarity below the Similarity Threshold set in the Odd Sample tab. Double-click on a record in the list and the position of the working window will be switched to the corresponding plot, making it easier for the user to compare and contrast the plots.
2. The result of "Same Spectrum Dissimilarities" shows all dissimilarity plots whose similarity is higher than the Similarity Threshold value set in the Odd Sample tab, double-click on the record in the list, and the position of the working window will be switched to the corresponding plot, which is convenient for the user to compare and view.
3. The result of "Similarity Cluster Analysis" shows the cluster analysis results of all similar plots, cluster ID indicates the corresponding cluster of the plot, -1 indicates that it does not belong to any cluster, and other values are the same, which means it belongs to the same cluster. Users can refer to the cluster situation to determine whether it is necessary to subdivide the annotation type. As with the above operations, it is possible to localize to each plot and view the plot as an image. There are several methods available for cluster analysis, and the relevant input parameters can also be adjusted. In the Cluster On drop-down box, you can set whether the object of clustering is a typical area within the patch (Local Sample) or the whole patch (Whole Parcel), and the clustering method has Optics, HDBSCAN and DBSCAN to choose from. Other parameters can be adjusted according to the clustering method, and the meanings of the parameters can be obtained by placing the mouse over the hints displayed on the parameter names.
## Attribute Information Grabbing
For the attribute fields in the acquisition result layer, if the external data source is set in the output layer settings, this operation realizes extracting information from the external data source and filling it into the target fields.
By clicking the Information Extraction icon
![image](https://github.com/grainseed/monitask/assets/12957225/57124018-d8f8-466a-b6b0-28029918d3ce)
, information can be automatically extracted from the data source and populated into the corresponding fields of the current collection spot layer according to the settings. This operation only updates the unfilled records each time, and subsequent newly collected patches will not be automatically filled, so you need to run this operation again.