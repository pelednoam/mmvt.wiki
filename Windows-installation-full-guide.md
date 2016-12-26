### Installation steps:
- Download and install [Blender](https://www.blender.org/download/)
- If you don't have git installed, install it from [here](https://git-scm.com/download/win)
- Create a folder named "mmvt". We'll call it the mmvt-root folder. 
- Open the git application (Git CMD). From the command line, go to the mmvt-root folder, and clone the MMVT code:
`git clone https://github.com/pelednoam/mmvt.git`. A folder name "mmvt" will be created under the mmvt-root folder. We'll call it the mmvt-code folder.
- Install [Anaconda](https://www.continuum.io/downloads), python 3.5 version.
- Open the "Anaconda Prompt" application. cd to the mmvt-code folder and run the mmvt setup:
`python -m src.setup`.

### The setup script steps:
- Installation of all the necessary python libraries. 
- Ask you to locate the Blender installation. Most likely it'll be in "C:\Program Files\Blender Foundation\Blender"
- Ask "Would you like to set default links to the MMVT's folders?". If you'll press "ok", the script will create all its folders under the mmvt-root folder. If you'll press "cancel", it will ask you where to create the following folders: 
    - mmvt: The folder where you all the MMVT files are going to be stored. The blender files (*.blend) will be placed in this folder. For each subject, a folder will be created and the output of the preprocessing scripts will be stored in that folder.
    - meg/eeg/fmri/electrodes: Where you are going to store the different data files. For the modalities you aren't going to use, just press cancel.
- Copy the mmvt resources files
- Install the mmvt addon in Blender

### After running the setup script
- Create a script for running Blender from the terminal. You can find such a script in the mmvt-code/misc/mmvt.bat. Try to run it. If it works, just create a shortcut to this file. Place the shortcut on your Desktop, and change the icon to the icon located in mmvt-code/misc/bleder.ico. If the bat file doesn't work, you'll need to change the location of blender.exe in the bat file. Don't change it in place. First, copy it to a different folder which isn't under mmvt-code folder, and only then create the shortcut.