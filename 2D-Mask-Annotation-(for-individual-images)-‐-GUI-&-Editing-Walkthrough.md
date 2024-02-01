# GUI (View Mode) Walkthrough

***

## Running the application
While in the /src directory, you can use the following command to run the app:

#### Linux - Bash
```
pipenv run python3 mask_lct_image.py -f <Path_To_Image> -o <Path_To_Ground_Truth_Annotations>.json [-p <Path_To_Predicted_Annotations>.json]
```
The Ground Truth annotations file may either be an old output file to be edited or a path to store the new outputs.
#### Windows - Command Prompt. Git Bash is not recommended
```
pipenv run python mask_lct_image.py -f <Path_To_Image> -o <Path_To_Ground_Truth_Annotations>.json [-p <Path_To_Predicted_Annotations>.json]
```
The Ground Truth annotations file may either be an old output file to be edited or a path to store the new outputs.

> **_NOTE:_** You may have to switch to "pipenv run python" or "pipenv run python3" depending on your python setup.

### Page Layout
Our tool has 2 windows in the 2D annotation mode -- a control window and an RGB image window. The user can resize these windows based on their preference, and all graphics update accordingly.

***

## Controls Window
The controls window is designed to enable Annotation Control. It also has a menu bar at the top that provides access to other functionality.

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
  * **Toggle Predicted or GT**: Toggle between viewing the predicted and ground truth annotations.

#### Add/Delete
  * **Add Mask**: **Please make sure to add a class label first, when starting annotation from scratch.** This button activates the Add Mask functionality. Click anywhere on the RGB image to start adding an annotation. A white line shows the next polygon edge for reference. Click again to add a new vertex. Keep clicking to add new vertices to the polygon. Finish adding the polygon by double-clicking at the last vertex. The new mask takes the last selected class label, and this label can be changed by selecting the appropriate one while the mask is selected.
  * **Delete Mask**: Click on the edge of any mask in the RGB image to select it. Click on the Delete Mask button to delete it.

#### Properties
  * **track_id**
    * **ID**: Displays the unique ID of the selected mask

  * **Annotation**
    * **Type**: Displays the type of the currently selected annotation. Either "Predicted" or "Ground Truth" will be displayed depending on the annotation.
    * **Class**: Displays the current class of annotation and allows for changing the annotation type of the currently selected annotation
    * **Add Custom Annotation**: Opens the "Add Custom Annotation" dialogue, allowing entry of custom annotation classes. New classes are appended to the Class dropdown.

  * **Confidence**: Set the confidence of a predicted mask as 101, to mark this predicted mask for active learning.

#### Timer
  * Click on the 'Set Timer' button to reset the timer (updates to this timer may not be continuous, but the outputs will be correct). The output JSON file stores the Annotation Start and End times when either of the 'Save' buttons are clicked and can be used at a later stage for analysis. For these times to make sense, **please make sure that you annotate each image in one go.**

**Exit Annotation Mode**: Exits annotation mode. If any changes have been made to the scene without saving, a confirmation window will be displayed.

***
## Adding a New Annotation
New annotations will be automatically set to the first annotation class in the class list. Activate the Add Mask functionality by clicking the Add Mask button. Now, click anywhere on the RGB image to start adding an annotation. A white line shows the next polygon edge for reference. Click again to add a new vertex. Keep left-clicking to add new vertices to the polygon. Finish adding the polygon by double-clicking at the last vertex. The new mask takes the last selected class label, and this label can be changed by selecting the appropriate one while the mask is selected.

## Selecting an Annotation
* To select an annotation in the scene, just click at any edge of the annotation. When a mask is selected, the polygon will be highlighted. In addition, under the properties section of the control window, the annotation class and type of the selected mask will be visible.
* Simply drag a vertex to resize an annotation polygon, or change its annotation class using the control window (The polygon will change color to the selected annotation class).


# Keyboard Shortcuts

- Ctrl + A to add masks
- Ctrl + D to deselect masks
- Del/Delete key to delete masks

