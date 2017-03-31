### Links?
Under the mmvt_root folder, you can find the links folder. The setup will create all its folders under the mmvt_root folder (unless you set the -d flag to 0, and chose a different location) and set the links to those folders. Beside of creating the actual links, a links.csv file will be created, storing the links locations.
When trying to find those folders, MMVT first tries to access the links. If a link is broken or doesn't exist MMVT will try to read it from the csv file. Worse case scenario, you can delete all the links (if exist), and just manually set the links.csv and re-run setup with the -f install_addon flag:

`python -m src.setup -f install_addon`
 
### Problems with creating the link to Blender
One of the links is to Blender folder, where the Blender executable file is placed. In such a case, you can finish the set, set this link manually (or just edit the links.csv file) and re-run the setup just to install the MMVT addon inside Blender:

`python -m src.setup -f install_addon`

### Problems with installing the external python libraries 

That can happen usually because of a bad internet connection or a firewall.
If you don't install the external libraries you'll be able only to open existing MMVT (blend) files. You also can't use the GUI of the setup to choose the folders locations. Don't set the -d flag to 0, run the setup, and after that, you can manually change the links or the links.csv. 