Answers for the exercise can be found [here](https://github.com/pelednoam/mmvt/wiki/Colin27-exercise---answers)
  
### **MEG**

1. Plot the brain activity in the MSIT neutral condition in a specific MNI coordinate.
   1. MNI coordinates: -12.03, -28.36, 43.63 
   1. time point 846
   1. a threshold to the activity 3.62
   1. Check the value at the coordinate.

**_Hints_**
   * Where am I panel.
   * Activity maps panel.
   * Data in vertex panel.
   * Show hide brain panel.
   * Appearance panel.


A script that solves this question can be found [here](https://github.com/pelednoam/mmvt/blob/master/notebooks/colin27_exercise_1.ipynb).

<br>
<br>

2. Find the 3 regions that show the largest difference between the conditions and plot activity.
    1. Change the threshold to 1.
    1. Plot MEG labels of the condition difference at time point 1300. 
    1. Look for the time window between 1240ms to 1350ms.

_**Hints**_
* Activity maps panel.
* Filter number of curves panel.

<br>
<br>

### Deep Electrodes

3) Plot the contrast between the conditions of all the electrodes.
   1. Find the depth electrode that shows the largest difference between the conditions at time 386.
   1. Select multiple electrodes on the same lead and inspect the signals in those electrodes.
   1. Plot the difference over all the electrodes at this time point.

_**Hints**_
* Appearance panel.
* Show Hide Brain.
* Filter number of curves panel.
* Activity maps panel.
<br>
<br>

4. Search for an interesting lead of electrodes and explore the individual electrodes in it. Explore the location in space and 2d slices. 

_**Hints**_
* Filter number of curves panel or Search panel.
* Electrodes panel.
* 2D orthogonal slices.
<br>
<br>

### **fMRI**	
5) Inspect the 3 most statistically significant clusters and the 3 largest size clusters. 
   1. The contrast of interest: non-interference-v-interference.
   1. T-value threshold: 3.
   1. Cluster size threshold: 300 voxels.

_**Hints**_

 fMRI panel.

<br>
<br>

### **EEG+MEG Sensors**
6. Inspect the signals measured at the EEG and MEG sensors and compare between them (Both temporally and spatially). 
   1. Inspect the two components at time 850 and 1240.
   1. Compare the components between the two conditions.
   1. Plot the topography over the sensors and compare between the same component for the two modalities.  

**_Hints_**
* Selection panel.
* Show hide panel.
* Activity maps panel.

