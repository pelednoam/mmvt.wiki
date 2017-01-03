### Installing the necessary python libraries:
- If you don't have python (3.4 and above) installed, install python 3.5.2 64 bit from [here] (https://www.python.org/ftp/python/3.5.2/python-3.5.2-amd64.exe) or 32 bit from [here](https://www.python.org/ftp/python/3.5.2/python-3.5.2.exe).
- You need to run the mmvt setup with the new python you've just installed (or with the python 3.4 and above you've already have installed). To find where the python.exe is located, open "Python 3.6 (64/32-bit)" application (or the already installed one), and write this command:
    
`import os, sys; os.path.dirname(sys.executable)`

The directory supposes to be something like: "C:\Users\your_user_name\AppData\Local\Programs\Python\Python35". 
- Open the command prompt (run -> cmd), cd to the mmvt-code folder and run the mmvt setup:
`python-dir\python -m src.setup` where python-dir is the folder where python is installed. 
