# shortcuts
In case the plug-in is activated to display the Monitask toolbar, you can use the following shortcut keys to perform the following operations:

* **Q**: Enter the state of feature pickup and display the type labeling side window.
* **E** : End the feature range pickup, finish outlining the feature patch range, and wait for determining the labeling type.
* **W** : End the feature range pickup, finish outlining the feature patch range, and label it as the last used label type (new in v0.9.2).
* **ESC**: Cancel the feature range pickup.
* **Shift+ESC**: Cancel the feature range pickup, and reset the working extent (new in v0.9.2).
* ** C **：Return to feature range pickup operation, every time you key in, you will go back one step, and cannot be restored.
* **1** ： Expand several pixels uniformly around the currently picked up feature range, the number of pixels to be expanded in each step is set in the Mask Related tab in Advanced, the default is 1 pixel.
* **2** : Shrink the current picked feature range inward evenly by a number of pixels, the number of pixels to be shrunk in each step is set in the Mask Related tab in Advanced, the default is 1 pixel.
* **X** ：According to the settings, extract the relevant attribute values corresponding to the spatial location from the relevant external data sources for the target attributes and fill them into the layer attribute items of the currently saved patch data.
* **V** ： Detect the consistency of the classification system and classification results used in the collected maps to provide reference information for judging the reliability of the classification results of the maps and carrying out optimization of the classification system.
* **D**: Activate or deactivate the change detection state. It can be activated only when there are more than two image layers. After activation, with the change of image display range, it will automatically detect the possibility of change between the two selected image layers, and the greater the possibility of change, the higher the transparency.
* **N** : Switches the display window to the next feature position according to the set guideline layer. This shortcut will only work if the guideline layer is set in the system settings and the corresponding icon is displayed on the toolbar.

# Tricks
**small parcels first, large ones later**

Choose to use the display resolution as the image resolution for determining the work area, first zoom in according to the large-scale requirements of the image detail acquisition requirements of the finer patches, and then reduce the image acquisition of a larger area, the boundary of the relatively low precision requirements of the features of the patches.

**Clear first, fuzzy later**

First collect map patches with clearer boundaries, and then collect feature patches with fuzzy boundaries.

**First known, then unknown**

Collect map plots with clearer feature types first, and then collect map plots whose feature types are not easy to be determined.

**same type first, then different types**

Collect plots belonging to the same labeling type first, and then collect plots of other labeling types, so as to be more efficient in selecting labeling types.

**Linear feature first, then piecewise**

Collect line feature map first, and then collect sheet feature map, which is conducive to controlling the effect of line feature collection.

**Exhaustion first, then shaping**

Collect the required feature maps first, and then edit and organize the collection results centrally, which is conducive to improving the collection efficiency.

**detailed class first, then coarse class**

Collect feature maps that can be clearly defined in detailed categories first, and then collect features that are difficult to define the types of small categories and can only define the types of coarse categories.
