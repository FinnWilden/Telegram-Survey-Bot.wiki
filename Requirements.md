## Hardware

To use the bot a computer with a continuously internet connection is required. Furthermore the computer must run all the time during the survey. This computer don't have to be a highend model.


## Software

### Operating system
We recommend the use of a Linux distribution as operating system, like [Ubuntu Server](https://ubuntu.com/download/server). For instructions how to install Ubuntu Server visit [this tutorial](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-server#0). If you are a newbie to linux and command line navigation, feel free to read [this tutorial](https://www.ubuntupit.com/the-50-best-linux-commands-to-run-in-the-terminal/).

### Python

To run the bot a python 3 installation is requiered. Many Linux distributions already have python 3 preinstalled. To install python 3 on a Ubuntu Server distribution you can follow the following steps:
-   Open a terminal window (only if you are using a graphical user interface)
-   Install the Ubuntu software properties by entering  
    ```sudo apt update```  
    and  
    ```sudo apt install software-properties-common```
-   Add the PPA repository with  
    ```sudo add-apt-repository ppa:deadsnakes/ppa```
-   Finally install python 3 with the two commands  
    ```sudo apt update```  
    and  
    ```sudo apt install python3.7```


Python 3 installation packages for Windows or MacOs can be downloaded on the [official site](https://www.python.org/downloads/).
> On Windows: Be sure to check the "Add Python 3.X to PATH" Checkbox

### Package-management-system

For the next step the package-management-system of python, called pip, is required. On Windows pip will be installed with the Python 3 installer. On Linux and MacOS pip must be installed manually. 
#### Install pip on Linux
On Linux (Ubuntu Server) enter the following commands in the terminal:  
```sudo apt update```  
```sudo apt install python3-pip```
#### Install pip on MacOS
On MacOS enter the following two commands in a terminal window:  
```curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py```  
```python3 get-pip.py```

#### Bot script
The last requirement is our bot script itself. You can download it here.

Next page: [Python module installation](https://github.com/Raze97/Telegram-Survey-Bot/wiki/Python-module-installation)
