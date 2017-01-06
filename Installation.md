If you are a windows user, [this](https://github.com/pelednoam/mmvt/wiki/Windows-installation-full-guide) is your tutorial.

### Installation steps:
- Download [Blender](https://www.blender.org/download/) (2.78 and above).
- Create a folder named "mmvt_root"
- Go to the mmvt_root folder, and clone the MMVT code (git clone https://github.com/pelednoam/mmvt.git)
- Install [Anaconda](https://www.continuum.io/downloads) (recommended), python 3.5 version. If you prefer to install only the necessary libraries, you can take a look [here](https://github.com/pelednoam/mmvt/wiki/Linux-Mac-python-installation-without-Anaconda).
- In case you want to reconstruct your own subjects or view your data also in slices mode, you should install the dev version of [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall) (look for Development Version). After that, source Freesurfer (if you have access to the Martinos center cluster, you should just source the dev version: source /usr/local/freesurfer/nmr-dev-env)
- Before running the mmvt setup, be sure that by typing 'python' in the terminal you are running python 3.4 and above. You can also create an alias to python 3
- Run the mmvt setup from the project's code folder: `python -m src.setup` . You can let mmvt use the default settings, or set them manually (read the section [Setup settings](https://github.com/pelednoam/mmvt/wiki/Installation/_edit#setup-settings)). You'll always be able to change it afterward.

- Create a script for running Blender from the terminal (and also source Freesurfer if you've installed it). You can find examples in misc/launch_mmvt for Linux and Mac, and misc/mmvt.bat for windows

### Setup settings
The setup script will create links to folders in your code folder, where it’ll put links to the following folders:
- subjects: A folder with several files from the FreeSurfer recon-all files. The preprocessing steps write to this folder, so it’s recommended not to use your recon-all folder, rather than creating another subjects folder,  and set the --remote_subject_dir flag to your original recon-all folder. The necessary files will be copied automatically. 
- mmvt: The folder where you all the MMVT files are going to be stored. The blender files (*.blend) will be placed in the mmvt root folder. For each subject, a folder will be created (mmvt\subject_name), and the output of the preprocessing scripts will be stored in that folder.
- blender: The folder where you downloaded Blender. The blender executable file supposes to be in this folder. 
- meg/eeg/fmri/electrodes: Where you are going to store the different data files. For the modalities you aren't going to use, just press cancel.

In case you don't want to use the gui for selecting your folders, before running the setup, run this command:

`python -m src.setup -f create_links_csv`
 
That will create the skeleton for the links.csv file in the links folder. Edit it manually, and run the setup.
