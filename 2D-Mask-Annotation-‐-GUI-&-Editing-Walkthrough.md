# GUI Walkthrough
--- ###  Video Walkthrough
--- Find a video walkthrough here:
--- [GUI Video Walkthrough](https://youtu.be/wKShXYItl-I)

***

## Running the application
While in the /src directory, you can use the following command to run the app:

### Linux - Bash
```
pipenv run python3 lct.py -f <Path_To_LCT_Directory>
```
### Windows - Command Prompt. Git Bash is not recommended
```
pipenv run python lct.py -f <Path_To_LCT_Directory>
```
> **_NOTE:_** You may have to switch to "pipenv run python" or "pipenv run python3" depending on your python setup.

### Page Layout
Our tool has 3 windows. A control window, a point cloud window, and an RGB image window. The user can resize these windows based on their preference and all graphics update accordingly.

***

## Controls Window
The controls window has 3 main sections: View, Scene Navigation, Annotation Control. As well as a menu bar at the top that provides access to other functionality
### Switching to different frames
The first option "Switch Frame" is used to step through frames, or to directly jump to a frame number
### Centering the point cloud view
After moving through the point cloud, it is sometimes useful to return to the original bird's eye view of the vehicle. The "Center Pointcloud View on Vehicle" does exactly that.
### Switching to different RGB Cameras
The drop-down menu next to "Switch RGB Sensor" is used to switch to different cameras. The heading of the currently selected camera is also shown in the pointcloud view as a red line centered on the vehicle.
### Searching for labels
If you don't see a certain annotation in the current frame, instead of manually searching the entire scene, you can select the annotation you want to search for using the Ground Truth Filter checkbox list. Clicking the "Next" and "Previous" buttons will jump between frames that actually contain the GT annotation you are searching for
### Filtering based on Confidence
Using the "Specify confidence threshold option" will set a minimum confidence score. After setting this value, the only annotations that will be displayed or searched will be at or above the specified confidence level. The level is a whole number that represents the confidence percentage. The user can also display the confidence levels of different objects using the "Show confidence Score" Checkbox
### Searching for errors
Since the names of predicted annotations may not match exactly with their ground truth counterparts, the user must specify the correct mapping between ground truth labels and predicted labels. This is done through the check-boxes at the bottom of the control window. The top set of check-boxes represent the GT labels, and the bottom set represent the Predicted labels. 
For example: lets assume that a user is trying to get a better idea of how well their model is detecting pedestrians. The dataset labels two classes of pedestrians: Children and Adults, but their model only labels generic Pedestrians. So the user would define the correct mapping by checking "Adult" and "Child" in the GT section of check-boxes and "Pedestrian" in the Predicted section. This tells the program that the GT annotations "Adult" and "Child" should match with the predicted annotation "Pedestrian"
Now the user can use the "Show unmatched GT annotations", "Show False Positives", and "Show Incorrect Annotations" check-boxes to only show the selected errors. This makes it easy to find errors in a cluttered scene.
### Searching entire scene for errors
The user doesn't have to manually search for errors in every frame. They can scan for errors through the scanning screen. This functionality is accessed through the "tools" drop-down in the menu bar at the top of the controls screen. Selecting the "Scan for errors" button will open a new window that shows a list of all the frames that contain the errors that are currently selected in the GUI. Opening each dropdown list of the frame has a list of the different errors. The user can then switch to the frame that has the error to visualize it.
​
## Point Cloud Window
### Navigation Controls
**Left mouse button:** Holding down the left mouse button while dragging allows the user to rotate the scene

**Right mouse button:** Holding down the right mouse button while dragging allows the user to translate the scene

**Mouse-wheel/scroll:** The mouse wheel or other scrolling gestures can be used to zoom in and out

**CTRL:** Holding down the control button and the left mouse button while dragging will also allow the user to translate the scene. This is useful when using a trackpad, since the right mouse button can be difficult to access.




# Editing Tool Walkthrough
## Video Walkthrough
A video walkthrough can be found here: [Editing Tool Walkthrough](https://youtu.be/WYdVjHIv8ag)


## Starting Annotation Editing Mode
To open the annotation editing mode, navigate to the menu bar. Under the tools menu, select "Add/Edit Annotations" and the editing control window will open.

<p align="left">
<img src="https://user-images.githubusercontent.com/35878041/220189352-a26638ad-0516-4da0-ac90-65a026ebbb2f.png"></img>
</p>

### Controls Window
<!--
![Controls Window](https://user-images.githubusercontent.com/35878041/220189431-e028ca8a-6cef-47b0-9af5-9498034e1dde.png)
-->
<img width="400" alt="image" src="https://github.com/ajedgley/ReBound/assets/62463007/f56019a9-4a3f-4f5b-a0be-779514494d2e">
<img width="402" alt="image" src="https://github.com/ajedgley/ReBound/assets/62463007/76d12a5d-2cde-4b0f-a658-587ce718c749">



#### Save
  * **Save Changes**: Saves edits to the datatype directly to the current file
  * **Save As**: Opens a dialogue window to select a location to save a new copy of the edited file
  * **Save and Propagate New Boxes**: Saves the newly added boxes in this frame, and moves to the next frame *with* the new boxes. The new boxes retain their position.
  * **Set Velocity of Propagated Box**: Set the velocity of the selected propagated boxes by pressing the above button, using the change in the position of the annotation between the two frames. On propagating to the next frame again, the saved velocity is used to determine the position of the box in the next frame.

#### General
  * **Switch Frame**: Use this field to switch between frames in the Annotation Edit mode. **Unsaved changes will be lost**.
  * **Center Pointcloud on Vehicle**: Centers the pointcloud with the bird's eye view of the ego vehicle.
  * **Toggle Predicted or GT**: Toggle between viewing the predicted and ground truth annotations.

#### Add/Delete
  * **Add Bounding Box**: Adds a new bounding box to the scene, centered on the vehicle. The box is automatically initialized with the first type of annotation listed in the dataset
  * **Delete Bounding Box**: Deletes the currently selected bounding box from the scene
#### Tools
  * **Current Tool Status**: Displays the currently selected mouse tool
  * **Toggle Translation/Rotation**: Toggles the current drag behavior of the mouse tool
  * **Current Drag Mode**: Toggles the direction of drag translation between "Horizontal"(X and Y axis) and "Vertical" (Z axis)
#### Camera
  * **Camera**: Selects current camera view in the RGB camera window
#### Properties
  * **track_id**
    * **ID**: Displays the unique ID of the selected box
    * **Show Trajectory**: Check this to see the trajectory of the selected box over several frames. The white line acts as a guide and joins the centroids of the box from the first and the last available frames. Searches a maximum of 3 frames before and after the current frame.
  * **Annotation**
    * **Type**: Displays the type of the currently selected annotation. Either "Predicted" or "Ground Truth" will be displayed depending on the annotation.
    * **Class**: Displays the current class of annotation and allows for changing the annotation type of the currently selected annotation
    * **Add Custom Annotation**: Opens the "Add Custom Annotation" dialogue, allowing entry of custom annotation classes. New classes are appended to the Class dropdown
  * **Confidence**: Set the confidence of a predicted box as 101, to mark this predicted box for active learning
  * **Position**: Displays and changes the X, Y, Z position of the currently selected annotation
  * **Rotation**: Displays and changes the X, Y, Z rotation of the currently selected annotation
> **_NOTE:_** Values are displayed in euler angles and newly entered values rotate the annotation by that angle
  * **Scale**: Displays and changes the X, Y, Z scale of the currently selected annotation
* **Edit Annotation Mode**: Exits annotation mode. If any changes have been made to the scene without saving, a confirmation window will display

***
## Adding a New Annotation
By clicking the "Add Bounding Box" button in the control window, a new annotation will be placed at the center of the scene on the vehicle. New annotations will be automatically set to the first annotation class in the class list.
## Selecting an Annotation
> **_NOTE:_** In order to select boxes in the scene, use CTRL + Left Click while clicking on a box

To select an annotation in the scene, hold CTRL and click near the center of the annotation. When a box is selected, the wireframe will be highlighted and a coordinate frame will be displayed at the center of the box. In addition, under the properties section of the control window will display the position, rotation, scale and annotation class of the selected box.

> **_NOTE:_** If it is difficult to select the particular box to modify, use the mouse wheel to zoom into the area where the box is located and try clicking again.

<p align="center">
<img src="https://user-images.githubusercontent.com/35878041/220191709-26e5ba8a-0989-4447-a3cb-262f3c7f9f88.png"></img>
</p>

## Modifying Annotation Properties
After selecting a box, the properties of the selected box will be displayed in the control window in editable fields. Inputting new values into any of the X, Y, Z fields will modify the particular property.  
> **_NOTE:_** Modifying values in the rotation fields will rotate the box by the given amount

Under the annotation section, the annotation class of the selected box can be changed. The box will change color to the selected annotation class.

## Changing the Annotation Class
After an annotation has been selected, in the properties section it will display the current annotation class for the box. To change the class, simply select the desired annotation class from the dropdown menu and it will automatically change the color of the box to reflect the new class.

## Using the Mouse Tools
Aside from selecting boxes using the mouse, hold SHIFT to click and drag a selected box around the scene. The mouse tool can be set to either translate the box around the scene horizontally or vertically, or it can be changed to rotate the box clockwise or counterclockwise around the Z axis.

## Propagating New Boxes and Setting Velocities
Click the 'Save and Propagate New Boxes to Next Frame' button. All the newly added (unsaved) boxes in the current frame will be propagated to the next frame, retaining their (global) positions. Optionally, set the velocity of these propagated boxes by selecting them, changing their position, and clicking the 'Set Velocity' button to set their velocity. Select another propagated box and repeat this process. Now, 'save and propagate' again. The boxes will be propagated and their positions will be determined according to their velocities.
