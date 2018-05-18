Python3 is already installed on unubtu18, here is what you should run before installing MMVT:
* sudo apt install python3-distutils
* sudo python3 resources/get-pip.py 
* sudo apt install python3-testresources
* sudo apt-get install python3-tk
* sudo apt-get install --no-install-recommends gnome-panel
* sudo apt install gnome-tweak-tool

For FreeSurfer to work, you should:
* sudo apt-get install csh
* sudo apt-get install tcsh
* wget -q -O /tmp/libpng12.deb http://mirrors.kernel.org/ubuntu/pool/main/libp/libpng/libpng12-0_1.2.54-1ubuntu1_amd64.deb 
* sudo dpkg -i /tmp/libpng12.deb \
* sudo rm /tmp/libpng12.deb
* sudo apt-get install libjpeg62-dev

gnome-desktop-item-edit --create-new ~/Desktop