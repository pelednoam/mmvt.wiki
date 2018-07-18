### Installation steps:
- Download and install the latest stable (2.79a) [Blender](https://download.blender.org/release/Blender2.79/blender-2.79a-windows64.msi).
- If you don't have git installed, install it from [here](https://git-scm.com/download/win).
- Create a folder named "mmvt_root".
- Open the git application - Git CMD.
- From the command line, go to the mmvt_root folder:
  1) Copy the folder path. <br>
     Example: `c:\Users\Jhon\Desktop\mmvt_root`   
  2) In the Git CMD terminal type the letters: cd hit space and paste the folder. <br>
     Example: `cd c:\Users\Jhon\Desktop\mmvt_root` 
- Clone the MMVT code to the new line opened in the terminal: `git clone https://github.com/pelednoam/mmvt.git`. 
- A folder named "mmvt" will be created under the mmvt_root folder. Rename it to mmvt_code folder.
- Install [Anaconda](https://www.anaconda.com/download/#windows) (recommended), python 3.6 version. If you prefer to install only the necessary libraries, you can take a look [here](https://github.com/pelednoam/mmvt/wiki/Windows-Installation-without-Anaconda).
- Open the "Anaconda Prompt" application. Go to the mmvt_code folder by using the cd command and run the mmvt setup:
`python -m src.setup`.
- **When the setup ends a message with directions will appear in the terminal. Please follow the instructions to complete the setup**. Here is an example of such a message:

Sorry, automatically installing external python libs in python will be implemented in the future.
Meanwhile, you can do the following:
1) Open a terminal window as administrator: Right click on the "Command Prompt" shortcut from the start menu and choose "Run as administrator"
2) Change the directory to "C:\Program Files\Blender Foundation\Blender\2.79\python".
3) Run "bin\python.exe C:\Users\Jhon\Desktop\mmvt\mmvt_root\mmvt_code\resources\get-pip.py"
4) Run "Scripts\pip install matplotlib zmq pizco scipy mne joblib tqdm nibabel pdfkit decorator Pillow scikit-learn gitpython"


### The setup script steps:
- Installation of all the necessary python libraries. 
- If the script won't find the Blender installation, it'll ask you to locate it. 
- In default, the script will create all its folders under the mmvt_root folder, unless you set the -d flag to 0. If so, it will ask you where to create the following folders (in brackets the folder's default name): 
    - mmvt ("mmvt_blend"): The folder where you all the MMVT files are going to be stored. The blender files (*.blend) will be placed in this folder. For each subject, a folder will be created and the output of the preprocessing scripts will be stored in that folder.
    - meg ("meg") / eeg ("eeg") / fMRI ("fMRI") / electrodes ("electrodes"): Where you are going to store the different data files. For the modalities you aren't going to use, just press cancel.

### After running the setup script
- Create a script for running Blender from the terminal. You can find such a script in the mmvt_code/misc/mmvt.bat. 
- Try to run it. If it works, just create a shortcut to this file. Place the shortcut on your Desktop, and change the icon to the icon located in mmvt_code/misc/bleder.ico.
- If the bat file doesn't work, you'll need to change the location of blender.exe in the bat file. Don't change it in place. First, copy it to a different folder which isn't under mmvt_code folder, and only then creates the shortcut.

You can find more information about how to run Blender from the terminal [here](https://docs.blender.org/manual/en/dev/render/workflows/command_line.html#platforms).

### How to create the links manually
In case you don't want to use the gui for selecting your folders, before running the setup, run this command:
`python -m src.setup -f create_links_csv`
That will create the skeleton for the links.csv file in the links folder. Edit it manually, and run the setup.
