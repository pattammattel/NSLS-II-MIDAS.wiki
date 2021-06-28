You have to build it from the source currently. In the future, a compiled version will be available. 

I highly recommend installing the package in a new python virtual environment. Refer to: https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/

1. install python 3.7 (No tested for later versions yet). Make sure you check 'ADD TO PATH' during the installation. If you already have this skip to the next step.
2. download or clone the MIDAS program files to a folder 
3. open a terminal program in the folder. (if not familiar check it here: https://www.groovypost.com/howto/open-command-window-terminal-window-specific-folder-windows-mac-linux/)
4. Run `pip install -r requirements.txt` or `pip3 install -r requirements.txt`
5. after all the downloads without errors, run `python main.py`. The program should appear now.

## Preview; MIDAS Main Window


![](https://github.com/pattammattel/NSLS-II-MIDAS/blob/main/Screenshots/Midas_Preview.JPG)


## Create a Desktop Shortcut (update on July 2021)

Once you have the files and packages installed, a desktop shortcut can be created. To do so run; `python midas_shortcut.py` at the same terminal. 