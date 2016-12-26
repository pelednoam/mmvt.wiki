### Installation steps:
- Download and install [Blender](https://www.blender.org/download/)
- If you don't have git installed, install it from [here](https://git-scm.com/download/win)
- Create a folder named "mmvt". We'll call it the mmvt-root folder. 
- Open the git application (Git CMD). From the command line, go to the mmvt-root folder, and clone the MMVT code:
`git clone https://github.com/pelednoam/mmvt.git`. A folder name "mmvt" will be created under the mmvt-root folder. We'll call it the mmvt-code folder.
- If you don't have python (3.4 and above) installed, install python 3.6 (64 bit) from [here](https://www.python.org/ftp/python/3.6.0/python-3.6.0-amd64.exe)
- You need to run the mmvt setup with the new python you've just installed (or with the python 3.4 and above you've already have installed). To find where the python.exe is located, open "Python 3.6 (64-bit)" application (or the already installed one), and write these two lines:
    
`import os, sys`
`os.path.dirname(sys.executable)`

The directory supposes to be something like: "C:\Users\your_user_name\AppData\Local\Programs\Python\Python36". 
- Open command prompt (run -> cmd), cd to the mmvt-code folder and run the mmvt setup:
`python-dir\python -m src.setup` where python-dir is the folder where python is installed. The setup script will first install all the necessary python libraries, then it'll create links to the following folders:
- subjects: A folder with several files from the FreeSurfer recon-all files. The preprocessing steps write to this folder, so it’s recommended not to use your recon-all folder, rather than creating another subjects folder,  and set the --remote_subject_dir flag to your original recon-all folder. The necessary files will be copied automatically. 
- mmvt: The folder where you all the MMVT files are going to be stored. The blender files (*.blend) will be placed in the mmvt root folder. For each subject, a folder will be created (mmvt\subject_name), and the output of the preprocessing scripts will be stored in that folder.
- blender: The folder where you downloaded Blender. The blender executable file supposes to be in this folder. 
- meg/eeg/fmri/electrodes: Where you are going to store the different data files. For the modalities you aren't going to use, just press cancel.

- Create a script for running Blender from the terminal (and also source Freesurfer if you've installed it). You can find examples in misc/launch_mmvt for Linux and Mac, and misc/mmvt.bat for windows


In case you don't want to use the gui for selecting your folders, before running the setup, run this command:

`python -m src.setup -f create_links_csv`
 
The will create the skeleton for the links.csv file in the links folder. Edit it manually, and run setup.
You can also run the setup without gui, using the gui flag:

`python -m src.setup --gui 0`