If you are a **_windows_** user, [this](https://github.com/pelednoam/mmvt/wiki/Windows-installation-full-guide) is the instalation guide for you.

### Installation steps:
- Download the latest stable [Blender](https://www.blender.org/). 
- Create a folder named "mmvt_root"
- Go to the mmvt_root folder, and clone the MMVT code: git clone https://github.com/pelednoam/mmvt.git
- If you're already using python 3.6 and above, you can just use your current installation. If not, it's recommended to install [Anaconda](https://www.continuum.io/downloads), python 3.x version. If you prefer to install only the necessary libraries, you can take a look [here](https://github.com/pelednoam/mmvt/wiki/Linux-Mac-python-installation-without-Anaconda).
- In case you want to reconstruct your own subjects or view your data also in slices mode, you should install the dev version of [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall) (look for Development Version). After that, source Freesurfer (if you have access to the Martinos center cluster, you should just source the dev version: source /usr/local/freesurfer/nmr-dev-env)
- Before running the mmvt setup, be sure that by typing 'python' in the terminal you are running python 3.4 and above. You can also create an alias to python 3
- Run the mmvt setup from the project's code folder: `python -m src.setup` 

### The setup script steps:
- Installation of all the necessary python libraries. 
- If the script won't find the Blender installation, it'll ask you to locate it. 
- In default, the script will create all its folders under the mmvt_root folder, unless you set the -d flag to 0. If so, it will ask you where to create the following folders (in brackets the folder's default name): 
    - subjects: A folder with several files from the FreeSurfer recon-all files. The preprocessing steps write to this folder, so it’s recommended not to use your recon-all folder, rather than creating another subjects folder,  and set the --remote_subject_dir flag to your original recon-all folder. The necessary files will be copied automatically.     
    - mmvt ("mmvt_blend"): The folder where you all the MMVT files are going to be stored. The blender files (*.blend) will be placed in this folder. For each subject, a folder will be created and the output of the preprocessing scripts will be stored in that folder.
    - meg ("meg") / eeg ("eeg") / fMRI ("fMRI") / electrodes ("electrodes"): Where you are going to store the different data files. For the modalities you aren't going to use, just press cancel.

### After running the setup script
- Create a script for running Blender from the terminal (and also source Freesurfer if you've installed it). You can find examples in misc/launch_mmvt for Linux and Mac.
You can find more information about how to run Blender from the terminal [here](https://docs.blender.org/manual/en/dev/render/workflows/command_line.html#platforms).

### How to create the links manually
In case you don't want to use the gui for selecting your folders, before running the setup, run this command:
`python -m src.setup -f create_links_csv`
That will create the skeleton for the links.csv file in the links folder. Edit it manually, and run the setup.
