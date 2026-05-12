### Goal of the following steps
Install Python and verify that it is correctly configured on your system so the bot can run properly.

## Python
### Python 3 installtion
To run the source code version of the bot a python 3 installation is requiered. Many Linux distributions already have python 3 preinstalled. To install python 3 on a Ubuntu Server distribution you can follow the following steps:
-   Open a terminal window (a text-based command window) if you are not already in one.
-   Install the Ubuntu software properties by entering  
```bash
sudo apt update
sudo apt install software-properties-common
```
-   Add the PPA repository with  
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
```
-   and finally install python 3 with the two commands  
```bash
sudo apt update
sudo apt install python3.7
```

If there was already a Python 3.6 version installed use [this tutorial](https://www.itsupportwale.com/blog/how-to-upgrade-to-python-3-7-on-ubuntu-18-10/) to upgrade to Python 3.7.

Python 3 installation packages for Windows or MacOs can be downloaded on the [official site](https://www.python.org/downloads/).
> On Windows: Be sure to check the "Add Python 3.X to PATH" Checkbox

### Package-management-system (pip)

For the next step the package-management-system of python (*pip*) is required. On Windows pip is already installed with Python 3. On Linux and MacOS pip must be installed manually:
On Linux (Ubuntu Server) enter the following commands in the terminal:  
```bash
sudo apt update
sudo apt install python3-pip
```

On MacOS enter the following two commands in a terminal window:  
```bash
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3 get-pip.py
```

### Used python modules

In the implementation of the bot script two libraries are used. First is the [Advanced Python Scheduler](https://github.com/agronholm/apscheduler) that lets us schedule Python code to be executed later. The second one is the [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) library, which provides a Python interface to the Telegram Bot API.
The libraries are installed by entering the two following commands:

```bash
pip3 install python-telegram-bot
pip3 install apscheduler
```

Or you navigate to the "Install" folder of the bot script in your terminal and enter:  
```bash
pip3 install -r requirements.txt
```

## Clone Repository from GitHub
If you want to use the source-code version of the bot and possibly work on it, we recommend cloning the repository with git. That way you can update, commit, and manage changes more easily.

To clone the repository, use:
```bash
git clone https://github.com/FinnWilden/Telegram-Survey-Bot.git
```

If git is not installed yet, you can find installation instructions here:
https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

If you do not want to use git, you can also download the latest source code as a ZIP file from the GitHub releases page and unpack it to a directory of your choice.

## Next step: [Configure the Telegram Survey Bot Tool](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Configure)
