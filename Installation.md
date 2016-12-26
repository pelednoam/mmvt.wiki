If you are a windows user, [this](https://github.com/pelednoam/mmvt/wiki/Windows-installation-full-guide) is your tutorial.

### Installation steps:
- Download [Blender](https://www.blender.org/download/)
- Download our latest code from github (git clone https://github.com/pelednoam/mmvt.git)
- In case you want to reconstruct your own subjects or view your data also in slices mode, you should install the dev version of [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall) (look for Development Version). If you have access to the Martinos center cluster, you should just source the dev version: source /usr/local/freesurfer/nmr-dev-env
- Run python -m src.setup from the project's code folder. You should use python 3.4 and above. Read this whole section before running the script.
- Create a script for running Blender from the terminal (and also source Freesurfer if you've installed it). You can find examples in misc/launch_mmvt for Linux and Mac, and misc/mmvt.bat for windows

The setup script will create a links folder in your code folder, where it’ll put links to the following folders:
- subjects: A folder with several files from the FreeSurfer recon-all files. The preprocessing steps write to this folder, so it’s recommended not to use your recon-all folder, rather than creating another subjects folder,  and set the --remote_subject_dir flag to your original recon-all folder. The necessary files will be copied automatically. 
- mmvt: The folder where you all the MMVT files are going to be stored. The blender files (*.blend) will be placed in the mmvt root folder. For each subject, a folder will be created (mmvt\subject_name), and the output of the preprocessing scripts will be stored in that folder.
- blender: The folder where you downloaded Blender. The blender executable file supposes to be in this folder. 
- meg/eeg/fmri/electrodes: Where you are going to store the different data files. For the modalities you aren't going to use, just press cancel.

In case you don't want to use the gui for selecting your folders, before running the setup, run this command:

`python -m src.setup -f create_links_csv`
 
The will create the skeleton for the links.csv file in the links folder. Edit it manually, and run setup.
You can also run the setup without gui, using the gui flag:

`python -m src.setup --gui 0`