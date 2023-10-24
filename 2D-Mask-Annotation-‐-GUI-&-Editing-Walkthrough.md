# GUI (View Mode) Walkthrough

***

## Running the application
While in the /src directory, you can use the following command to run the app:

### Linux - Bash
```
pipenv run python3 mask_lct.py -f <Path_To_ReBound_Data_Format_Directory>/<scene-name>
```
### Windows - Command Prompt. Git Bash is not recommended
```
pipenv run python mask_lct.py -f <Path_To_ReBound_Data_Format_Directory>/<scene-name>
```
> **_NOTE:_** You may have to switch to "pipenv run python" or "pipenv run python3" depending on your python setup.

### Page Layout
Our tool has 2 windows in the 2D annotation mode -- a control window and an RGB image window. The user can resize these windows based on their preference, and all graphics update accordingly.

***

## Controls Window
The controls window has 3 main sections: View, Scene Navigation, Annotation Control. As well as a menu bar at the top that provides access to other functionality

### Switching to different frames
The first option, "Switch Frame" is used to step through frames, or to directly jump to a frame number.

### Switching to different RGB Cameras
The drop-down menu next to "Switch RGB Sensor" is used to switch to different cameras. The heading of the currently selected camera is also shown in the pointcloud view as a red line centered on the vehicle.

### Searching for labels
If you don't see a certain annotation in the current frame, instead of manually searching the entire scene, you can select the annotation you want to search for using the Ground Truth Filter checkbox list. Clicking the "Next" and "Previous" buttons will jump between frames that actually contain the GT annotation you are searching for.

### Filtering based on Confidence
Using the "Specify confidence threshold option" will set a minimum confidence score. After setting this value, the only annotations that will be displayed or searched will be at or above the specified confidence level. The level is a whole number that represents the confidence percentage. The user can also display the confidence levels of different objects using the "Show confidence Score" Checkbox.



# Editing (Edit Mode) Walkthrough


## Starting Annotation Editing Mode
To open the annotation editing mode, navigate to the menu bar. Under the tools menu, select "Add/Edit Annotations" and the editing control window will open.


### Controls Window


#### Save
  * **Save Changes**: Saves edits to the datatype directly to the current file.
  * **Save As**: Opens a dialogue window to select a location to save a new copy of the edited file.

#### General
  * **Switch Frame**: Use this field to switch between frames in the Annotation Edit mode. **Unsaved changes will be lost**.
  * **Toggle Predicted or GT**: Toggle between viewing the predicted and ground truth annotations.

#### Add/Delete
  * **Add Mask**: Activates the Add Mask functionality. Click anywhere on the RGB image to start adding an annotation. A white line shows the next polygon edge for reference. Click again to add a new vertex. Keep clicking to add new vertices to the polygon. Finish adding the polygon by double-clicking at the last vertex.
  * **Delete Mask**: Click on the edge of any mask in the RGB image to select it. Click on the Delete Mask button to delete it.

#### Camera
  * **Camera**: Selects current camera view in the RGB camera window

#### Properties
  * **track_id**
    * **ID**: Displays the unique ID of the selected mask

  * **Annotation**
    * **Type**: Displays the type of the currently selected annotation. Either "Predicted" or "Ground Truth" will be displayed depending on the annotation.
    * **Class**: Displays the current class of annotation and allows for changing the annotation type of the currently selected annotation
    * **Add Custom Annotation**: Opens the "Add Custom Annotation" dialogue, allowing entry of custom annotation classes. New classes are appended to the Class dropdown.

  * **Confidence**: Set the confidence of a predicted mask as 101, to mark this predicted mask for active learning.

* **Edit Annotation Mode**: Exits annotation mode. If any changes have been made to the scene without saving, a confirmation window will display

***
## Adding a New Annotation
New annotations will be automatically set to the first annotation class in the class list. Activate the Add Mask functionality by clicking the Add Mask button. Now, click anywhere on the RGB image to start adding an annotation. A white line shows the next polygon edge for reference. Click again to add a new vertex. Keep left-clicking to add new vertices to the polygon. Finish adding the polygon by double-clicking at the last vertex.

## Selecting an Annotation
* To select an annotation in the scene, just click at any edge of the annotation. When a mask is selected, the polygon will be highlighted. In addition, under the properties section of the control window, the annotation class and type of the selected mask will be visible.
* Simply drag a vertex to resize an annotation polygon, or change its annotation class using the control window (The polygon will change color to the selected annotation class).

<p align="center">
<img src="https://user-images.githubusercontent.com/35878041/220191709-26e5ba8a-0989-4447-a3cb-262f3c7f9f88.png"></img>
</p>
