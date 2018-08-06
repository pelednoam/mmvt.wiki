# Interaction

### _Mouse_ 

**Emulate 3 Button Mouse** 

* **RMB** - Right Mouse Button 

* **MMB** - Middle Mouse Button 

* **LMB** - Left Mouse Button 

Blender can be configured to work with pointing devices which do not have an MMB (such as a two-button mouse, Apple’s single-button mouse, or laptop touch-pad). The functionality of the three mouse buttons will then be emulated with key/mouse button combinations as shown in the table below. 

**Shortcuts for supported mouse hardware**

| 3-button Mouse    | 2-button Mouse | Apple Mouse                                |
|:-----------------:|----------------|--------------------------------------------|
| LMB               | LMB            | LMB (mouse button)                         |
| MMB               | Alt-LMB        | Alt-LMB (Option/Alt key + mouse button)    |
| RMB               | RMB            | Cmd-LMB (Command/Apple key + mouse button) |

 

Mouse/Keyboard combinations referenced in this manual can be expressed with the combinations shown in the table. 
For example: 
* MMB drag becomes Alt-LMB drag. 
* Shift-Alt-RMB becomes Shift-Alt-Cmd-LMB on a single-button mouse. 

<br>
 
### _Selection_

**Selection of an object** – Press the RMB.  
**Moving the cursor position** – Press the LMB. 

<br>

### _View Manipulation_

**Orbit** - Rotate the 3D View by holding the MMB.  
**Move** - Move the 3D View by holding Shift-Alt-RMB buttons and dragging the object.  
**Zoom Style** - Zoom in and out by scrolling MMB. 

<br><br>

### _Buttons_ 

* **Operation Buttons**  
<img src=https://user-images.githubusercontent.com/35853195/43728086-f8d68eca-9971-11e8-9663-9481dc763053.png>  

These are buttons that perform an operation when clicked with LMB.  

* **Color Buttons**  
<img src=https://user-images.githubusercontent.com/35853195/43728214-59f3e9b4-9972-11e8-9eb6-c6535d67846d.png> 
 
The color button stores a color value shown in its background. LMB buttons opens the Color Picker.  

* **Radio Buttons**  
<img src=https://user-images.githubusercontent.com/35853195/43728087-f8e39408-9971-11e8-976d-d09723751595.png>  

Radio buttons are used to choose from a small selection of “mutually exclusive” options.  

* **Number Buttons**   
<img src=https://user-images.githubusercontent.com/35853195/43728085-f8c499f4-9971-11e8-8766-01bfe66a3af3.png>  

Number buttons hold numeric values.   

Number buttons can be identified by the triangles pointing left (◂) and right (▸) on the sides of the button. The second type number sliders have a bar in the background and are used for values in a range, e.g. percentage values. Both types have round corners. In most cases they contain a name and a colon followed by the number. The value can be edited in several ways: 

  1.  In/Decremental Steps  
      To change the value in steps, click LMB on the small triangles (number button only). 

  1. Dragging  
     To change the value in a wider range, hold down LMB and drag the mouse to the left or right. Hold Ctrl to snap to the 
     discrete steps while dragging or Shift for precision input. 

  1. Text Input  
     Press LMB or Return to edit the value as a text field.  
     When entering values by hand, this button works like any other text field:  

     1. Press Return or LMB outside the field to apply the change. 

     1. Press Esc or RMB will cancel the value. 

     1. Press Tab to jump to the next number button or Ctrl-Tab for the previous. 

     1. Press Minus while hovering over the button to negate the value. 

 
<br><br>
 

# Panels 

<br>

### _Appearance_ 

* **Activity maps** – The whole brain is one object. 

* **ROIs** – Each label is a separate object. 

* **Rendered Brain** – Rendered view of the brain (including transparency and light). 

* **Solid Brain** –  

* **Pial** – Pial brain view. 

* **Inflated** – Inflated brain view. 

* **Flat** – Flat brain view. 

* **Inflating** – Sets the value between Pial view (value = -1.00), Inflated view (value = 0.00) and Flat view (value = 1.00). 

* **Hemis Dist** – Sets the distance value between the hemispheres. 

* **Electrodes** – Show/Hide electrodes. 

* **MEG sensors** - Show/Hide MEG sensors. 

* **EEG sensors** - Show/Hide EEG sensors. 

* **Snap Cursor to Cortex** – The cross stays on the cortex when clicked. 

* **Background** – Changes the background of the brain display section. 

 <br>

### _Show Hide Brain_ 

* **Hide Left** – Hide/Show left hemisphere. 

* **Hide Right** - Hide/Show right hemisphere. 

* **Hide Subcorticals** - Hide/Show subcortical region. 

* **Hide Only One Side** – Changes the ‘Hide Subcorticals’ button into two buttons which Hide/Show left or right side of the subcortical region. 

* **Hide Cerebellum** - Hide/Show the cerebellum. 

* **Axial** – Moves the brain to an Axial view. 

* **Coronal** - Moves the brain to a Coronal view. 

* **Sagittal** - Moves the brain to a Sagittal view. 

* **Split Lateral** – Splits the hemispheres into lateral view. 

    After pressing the button changes into: 

    **Split Medial** – Turns the hemispheres into medial view. 

    After pressing the button changes into: 

    **Normal View** - Changes the brain back to regular view. 

* **Rotate The Brain** – When the box is checked the brain starts to rotate according the values that were set to the x,y,x axis below the check box. 

* **Save an Image Each Rotation** – Saves an image each rotation according the values that were set to the x,y,x axis below the check box. 
    The pictures are saved inside the ‘figures’ folder under the subjects’ name folder.  
    Example:  ..\ mmvt\mmvt_root\mmvt_blend\colin27\figures  

* **X,Y,Z**– Sets the value of the x,y,z axis for the brain rotation (The brain rotation starts after checking the ‘Rotate The Brain’ check box). 

* **Center View** – Moves the brain back to the center of the window.  

* **Show Only Rendered Objects** – Removes the crosshairs and other descriptive markers. 

 <br>

### _Selection_ 

* **List** – Selects the condition that will be displayed. 

* **Cortical Labels** – Selects all ROIs.  

* **Electrodes** – Selects all the electrodes to show their data. 

* **MEG Sensors** – Selects all the MEG sensors to show their data. 

* **EEG Sensors** - Selects all the EEG sensors to show their data. 

* **Deselect All** – Deselects all the selected data. 

* **Fit Graph Window** – Scales the graph to fit the window optimally. 

* **Curves Separation** – Separates the curves in the graph  

* **Calc Best Curves Separation** – Separates automatically the best distance between the curves in the graph. 

* **X** – Restarts the curves separation. 

* **Fit Graph on Selection** - Scales optimally the graph upon selection. 

* **Always Find the Best Curves Separation** – When checked separates automatically the best distance between the curves in the graph. 

* **Maximize Graph** – Fits the graph to the whole window (hides brain view). 

* **Minimize Graph** – Resizes the graph back to the original size. 

 
<br>
 

### _Activity Maps_  

* **Threshold** – Sets the threshold to plot the activity. 

* **Set Time** – Sets the time to plot the activity. 

* **Use abs** – Plots only the activity with an absolute value above the threshold. 

* **Color ROIs Homogeneously** – Plots each cortical ROI as an object. 

* **List** – Selects the condition to plot the MEG labels activity. 

* **Plot MEG** - Plots MEG activity. 

* **Plot MEG Peak** - Displays the time and location with the highest peak. 

* **Plot MEG Peak Options list** -  

    **Absolute Peak** – Finds the absolute peak. 

    **Positive Peak** – Finds the positive peak. 

    **Negative Peak** - Finds the negative peak. 

* **Min** - Max Percentile – Sets the percentiles that are being used to calculate the min & max colorbar’s values. 

* **List** – Selects the condition to plot the MEG labels activity. 

* **Plot MEG Labels** – Plots the MEG Labels activity according the selected condition. 

* **List** – Selects the contrast to plot the fMRI activity. 

* **Plot fMRI File** – Plots the fMRI activity according the selected condition. 

* **List** – Selects the condition to plot the MEG sensors activity. 

* **Plot MEG Sensors** – Plots the MEG sensors activity according the selected condition. 

* **List** – Selects the condition to plot the EEG sensors activity. 

* **Plot EEG sensors** – Plots the EEG sensors activity according the selected condition. 

* **List** – Selects the condition to plot the electrodes activity. 

* **Plot Electrodes** – Plots the electrodes activity according the selected condition. 

* **List** – Selects the file to color manually. 

* **Color Manually** – Colors according the selected file. 

* **Plot Labels as Contour** – Plots the labels as contours only. 

* **Plot a Label** – Plots label files of MNE type. 

* **Clear** – Clears all the plotted activity. 

 <br>

### _Colorbar_ 

* **List** – Selects the colorbar color palette. 

* **Title** – Renames the colorbar title is the display area. 

* **Min** – Sets the minimum value of the colorbar. 

* **Max** – Sets the maximum value of the colorbar. 

* **Hide Center** – Hides the center of the colorbar. 

* **Precision** – Sets the number of the decimal places in the colorbar.  

* **Lock Values** – Locks the colorbar values. 

* **Update Location** – Centers the colorbar position the display area. 

 <br>

### _Fmri_ 

* **List** – Selects the contrast for the cluster analysis.  

* **List of Clusters** – Displays a list of clusters. The list can be sorted and refined by the parameters below. Each cluster can be chosen to show detailed information below. 

* **Sort** – Sorts the clusters list by either t-value or size. 

* **Refine Clusters** – Opens further options to refine the clusters list. 

* **Clusters t-val Threshold** – Sets the threshold for the t-value to sort the clusters list. 

* **Clusters size Threshold** – Sets the threshold for the size to sort the clusters list. 

* **Starts With** – Find clusters by name or the few first letters that their name starts with. 

* **Left Hemisphere** – Show only the clusters in the list from the left hemisphere. 

* **Right Hemisphere** – Show only the clusters in the list from the Right hemisphere. 

* **Plot Clusters Contours** – Plots the label contours of the selected clusters. 

* **Color pallet** - Sets the color to plot the labels contours 

* **Listen to Left Clicks** – Finds and selects the closest cluster to the cursor each time left mouse clicked. 

* **Plot all Blobs** – Plots all the clusters in the list. 

* **Nearest Cluster** – Finds the closest cluster to the cursor. 

* **Load volume fMRI file** – Pre-process fMRI data using Free Surfer. 

* **Clear** – Clears all the plotted clusters. 

<br> 

### _Where Am I_

* **Tkreg Ras (Surface)** – Sets the cursor according to Free Surfers x, y, z tkreg coordinates.  

* **Mni305** - Sets the cursor according to x, y, z tmni305 coordinates (same as RAS coordinates in Free Surfer). 

* **T1 Voxel** - Sets the cursor according to x, y, z T1 Voxel coordinates. 

* **Text Line** – Shows the name of atlas in use. 

* **Find Closest Object** – Finds the closest object to the cursor. 

* **List** – List of different atlases. 

* **Find Closest Label** – Finds the closest label to the cursor according to the chosen atlas above. 

* **Find Each Click on Brain** – Finds the closest label each time an area clicked (right click) on the brain. 

* **Plot labels Contour** – Plots the selected label’s contour. 

* **Clear** – Clears all the plotted labels. 

<br> 

### _Play_ 

* **From** – Sets the starting time point of the activity.  

* **To** – Sets the ending time point of the activity.  

* **Dt** –  transition 

* **List** – Chooses the displayed modality. 

* **Play Buttons**

* **Render to a Movie** – Renders each frame. 

* **Save Images** – Saves the played images in the subject’s ‘movies’ folder. 
    Example: ..mmvt_root/mmvt_blend/colin27/movies 

* **Rotate the Brain While Playing** – Rotates the brain while playing according to the x,y,z axis set bellow. 

* **X,Y,Z** – Sets each rotation axis. 

* **Create Movie** – Concatenates the frames into a video.  

* **Frames Per Second** – Sets the frames per second for the video. 

 <br>

### _Filter Number of Curves_ 

* **List** - Selects the condition that will be displayed. 

* **Top K** – Sets the top curves number. 

* **From** – Sets the starting time point of the activity.  

* **To** – Sets the ending time point of the activity.  

* **Selection Type** – List of modalities. 

* **Filter Function** - List of functions.  

* **Mark Selected Items** - Shows the filtered objects on the brain. 

* **Filter ___** - Filters the modality according the preferences set above. 

* **Clear Filtering** – Clears the filtered curves 

* **Closest Curve to Cursor** – Shows the name of the closest curve to the cursor below the button. 

* **Show One by One** – Shows each curve separately. 

* **List** – List of the filtered curves. 

* **Filter Curves** – Filters curves by name or first letters. 

 <br>

### _Freeview_ 

* **Load fMRI** – Loads the volumetric fMRI data into Freeview. 

* **Load Electrodes** - Loads the electrodes coordinates into Freeview. 

* **Load Pial** - Loads the pial surface data into Freeview. 

* **Load Dura** - Loads the dura surface into Freeview. 

* **Open Freeview** – Opens Freeview. 

* **Goto Cursor** – Changes the cursor position that was saved in Freeview. 

* **Save Cursor** – Saves the MMVT cursor position to be viewed on Freeview. 

 <br>

### _Render_ 

* **Save Image** – Saves an image of the brain area.  

* **Save all Perspectives** – Saves all the major perspectives of the brain (Anterior, Inferior, Superior, Posterior, Left, Right, Medial). 

* **Save the Colorbar** – Saves an image only of the colorbar. 

* **Colorbar** – Adds colorbar to the saved images (check this box before saving the images). 

* **Ticks** – Sets the number of ticks in the colorbar. 

* **Size** – Sets the size of the ticks in the colorbar. 

* **Split Views** – Saves both sides of the split brain in one image. 

* **Fit Image into View** – Fits automatically the view on the brain when the image is saved. 

* **Folder Path** – Sets the saved images location. 

* **List** – Sets the image file type. 

* **Camera View** – Switches the appearance into Rendered Brain mode and captures all the presented objects in the camera view. 

   *After pressing the button more settings regarding the camera view are opened and the button changes its name to ‘Object View’. 

   * **Object View** – Exits the camera mode. 

   * **Quality** – Sets the resolution of the image (size of the image file). 

   * **Render** – Saves the image in the subjects ‘figures’ folder. 

       Example: ..mmvt_root/mmvt_blend/colin27/figures 

   * **Background rendering** – Renders via another Blender in the background.  

   * **Lighting** – Changes the light levels.  

       *Tip: Very useful when rendering with white background. Lower the light level to have a better contrast. 

   * **Show Camera Props** – Opens fields to change the axis value of the camera view. 

* **View Distance** – Changes the distance of the 3D brain modal from the front (changes the size of the brain). Same can be done by scrolling the MMB. 

* **Resolution** – Sets the resolution of the image. 

* **Black/White** – Sets the background color of the brain & colorbar. 

<br> 

### _Search Panel_ 

Searches all objects types in MMVT. 

 <br>

### _Load Results_ 

* **Load stc File** – Loads an MNE source estimate file. 

* **Load Evokes File** – Loads an MNE evokes file by creating the sensors objects and importing the sensors level evoked response. 

* **Load Surface nii File** – Loads surface NIfTI files (nii, nii.gz, and mgz).  

<br> 

### _Transparency_ 

*Works only in rendered brain. 

* **Show Solid Brain** – Sets the transparency value from 0 to 1 (mostly transparent to mostly opaque).  

* **Depth** – Sets the amount of surface layers that will be seen. 

<br> 

### _Data in Vertex_

Shows the value in the selected vertice. 

<br>

### _Slicer_ 

* **List** – Sets the slicing axis. 

* **Slice Brain** – Slices the brain according to the axis and the cross position. 

* **Clear Slice** – Resets the brain. 

* **Show full Slice** – Shows the full image of the slice. 

* **Xmin** – Sets the black color intensity in the brain slices. 

* **Xmax** – Sets the white color intensity in the brain slices. 

* **Slices Zoom** – Zooms in the slices view. 

* **Zoom Around Voxel** – Zooms around the center of the cross. 

* **Voxels** – Sets the square number of voxels displayed in the slices view. 

* **Smooth** – Smooths the slices view. 

* **Plot Cross** – Hides/Shows the cross in the slices view. 

* **Mark Voxel** – Hides/Shows the cross center. 

* **Plot Pial** – Plots the Pial surface on the slices view. 

* **Color pallet** – Sets the color of the plotted Pial surface. 

 <br>

### _Cortical Labels_  

* **Cortical Labels Data:** 

    * **List** - Selects labels file from the subject’s labels folder: 

       ../mmvt_root/mmvt_blend/colin27/labels/labels_data 

    * **Color Labels Homogeneously** – Colors the labels after pressing the ‘Plot labels’ button )works only in ROIs mode). 

    * **Find Label on Click** – Writes labels name below the checkbox each time LMB clicked on the brain.  

    * **Plot Label’s Contour** – Plots labels contour each time LMB clicked on the brain. 

    * **Plot Labels** – Plots labels on the brain. 
   
* **Load Labels File** – Loads labels data file (npz/mat). 

* **Contours:**

    * **List** – Selects the atlas to plot the labels contour. 

    * **Plot Contours** – Plots the labels contours according the selected atlas above. 

    * **List** – List of all labels names. Plots selected label contour. 

* **Creating a New Label:** 

    * **Text Area** - Creates the labels name. 

    * **Radius (mm)** – Selects the labels radius. 

    * **Grow a Label** – Creates the label according the features selected above. 

* **Clear Contours** – Clears the plotted contours. 

* **Clear** – Clears all. 

 <br>

### _Scripts_ 

* **List** – List of script in the folder: ?? 

* **Run Script** – Runs the selected script above. 

<br> 

### _Stream_  

* **List** – Streaming types  

* **Edit Settings** – Edits streaming setting. 

* **Stream data** – Starts to listen to the streaming data. 

* **Save Streaming Data** – Records the streaming data. 

    *Adds another option in the list to play the data under the term ‘offline’. 

* **Curves Separation** – Separates  the curves in the Y axis. 

 <br>

### _Electrodes_

* **List** – Selects leads name. 

* **List** – Selects each electrode on the selected lead. 

* **Display Window** – Shows the regions names and the probabilities for where the signals coming from. 

* **Show Only the Current Lead** – Shows only the last selected leads. 

* **Color Probabilities** – Plots the labels with the highest probabilities the signal for the electrode was received from. 

* **Left Hemi** – Shows only the electrodes in the left hemisphere. 

* **Right Hemi** -  Shows only the electrodes in the right hemisphere. 

* **Rotate View on Click** – Rotates the view of the brain to show the selected electrode. 

* **Show Leads** – Shows the leads connecting the electrodes. 

* **Color Electrodes** – Colors all the electrodes with the selected color. 

* **Color Bar** – Selects the color to color the electrodes. 

* **Listen to Keyboard** – Opens a window with instructions on how to use the keyboard to select electrodes. 

* **Clear** – Clears all the plotted activity.  

    *For deselecting the electrodes go to the ‘Selection Panel’ and press the ‘Deselect All’ button. 

 <br>

### _Import Objects and Data_
 
* **Update MMVT** – Updates the tool with the latest version. 

    *Works on Linux only. 

**Anatomy**

* **Atlas Name** – The brain is parcellated according to this atlas. 

* **Import Brain** - Imports all the brain objects created using the anatomy preprocessing pipeline (src.preproc.anatomy). 

* **Import Flat Surface** – Imports the flat brain. 

* **Electrodes**

* **Electrodes’ Radius** – Sets the electrodes/spheres radius. 

* **List** – Selects the electrodes position file. 

* **Bipolar** – Sets whether the electrodes are bipolar or not.  

* **Import Electrodes** – Imports the electrode objects. 

* **Add Data to Electrodes** – Adds the data to the electrodes. 

* **Load Electrodes Positions** – Loads electrodes coordinates from a given file. 

* **Overwrite** – Overwrites the existing electrodes data. 

**MEG Source Estimate** 

* **List** – Selects the source estimated evoked response.  

* **Add MEG Data to Brain** – Adds the evoked data.  

* **Labels**   

* **Overwrite** – Overwrites the existing evoked data. 

* **Import Unknown** – Imports the data of all unknown labels. 

* **Diff** 

**MEG Sensors** 

* **Import MEG Sensors** – Imports MEG Sensors objects. 

* **List** 

* **Add data to MEG Sensors** – Adds MEG sensors data.
 
**EEG Sensors** 

* **Import EEG Sensors** – Imports EEG Sensors objects. 

* **List**

* **Add data to EEG** - Adds MEG sensors data. 

 <br>

### _Connections_ 

* **List** – Selects the connectivity file. 

* **Check Connections** – Checks the connections number above the threshold. 

* **Create Connections** – Imports the connections objects. 

* **Threshold** – Sets the threshold to calculate the connections number. 

* **List** – Selects the method used to calculate the number of connections using the threshold 

* **List** – Displays the connections within/between hemispheres. 

* **Filter Nodes** – Hides all the nodes with no edges. 

* **Update** 

 

 

 

 

 