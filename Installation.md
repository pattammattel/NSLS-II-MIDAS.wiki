## Using Conda

1. Download the latest Anaconda (https://www.anaconda.com/products/individual)
2. download or clone the MIDAS program files to a folder 
3. ### Easy Install for Windows Users Only 
   1. double click on the `conda_install.bat` file
   2. go get a coffee or snack. Installation takes a while :)
   3. once you see the terminal inactive, double click on `MIDAS Application.bat` file. The application should appear now.
   4. (Optional) Right-click on the  `MIDAS Application.bat` file and create a shortcut to the desktop or another desired location









You have to build it from the source currently. In the future, a compiled version will be available. 

1. install python 3.7 (No tested for later versions yet). Make sure you check 'ADD TO PATH' during the installation. If you already have this skip to the next step.
2. download or clone the MIDAS program files to a folder 
3. open a terminal program in the folder. (if not familiar check it here: https://www.groovypost.com/howto/open-command-window-terminal-window-specific-folder-windows-mac-linux/)
4. Run `pip install -r requirements.txt` or `pip3 install -r requirements.txt`
5. after all the downloads without errors, run `python main.py`. The program should appear now.

Note: I highly recommend installing the package in a new python virtual environment. Refer to: https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/

## Preview; MIDAS Main Window


![](https://github.com/pattammattel/NSLS-II-MIDAS/blob/main/Screenshots/Midas_Preview.JPG)


## Create a Desktop Shortcut (update on July 2021)

Once you have the files and packages installed, a desktop shortcut can be created. To do so run; `python setup.py` at the same terminal. 