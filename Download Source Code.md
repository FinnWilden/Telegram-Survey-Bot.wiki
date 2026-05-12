## Goal of the Following Steps

Install Python and verify that it is correctly configured on your system so the bot can run properly.


## Python

### Install Python 3

To run the source code version of the bot, a Python 3 installation is required.

Many Linux distributions already include Python 3 by default. To install Python 3 on an Ubuntu Server system, follow these steps:

- Open a terminal window (a text-based command window) if you are not already in one.
- Install the Ubuntu software properties package by entering:

```bash
sudo apt update
sudo apt install software-properties-common
```

- Add the PPA repository with:

```bash
sudo add-apt-repository ppa:deadsnakes/ppa
```

- Finally, install Python 3 using the following commands:

```bash
sudo apt update
sudo apt install python3.7
```

If Python 3.6 is already installed, you can use [this tutorial](https://www.itsupportwale.com/blog/how-to-upgrade-to-python-3-7-on-ubuntu-18-10/) to upgrade to Python 3.7.

Python 3 installation packages for Windows or macOS can be downloaded from the [official Python website](https://www.python.org/downloads/).

> On Windows: Be sure to check the "Add Python 3.X to PATH" checkbox during installation.


### Package Management System (pip)

For the next steps, Python's package management system (*pip*) is required.

On Windows, pip is usually installed automatically together with Python 3.

On Linux and macOS, pip may need to be installed manually.


#### Linux (Ubuntu Server)

Enter the following commands in the terminal:

```bash
sudo apt update
sudo apt install python3-pip
```


#### macOS

Enter the following commands in a terminal window:

```bash
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3 get-pip.py
```


### Required Python Modules

The bot uses two main Python libraries:

- [APScheduler](https://github.com/agronholm/apscheduler)  
  Used to schedule Python code execution at specific times.

- [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot)  
  Provides a Python interface for interacting with the Telegram Bot API.

Install the libraries using the following commands:

```bash
pip3 install python-telegram-bot
pip3 install apscheduler
```

Alternatively, navigate to the `Install` folder of the bot project in your terminal and run:

```bash
pip3 install -r requirements.txt
```


## Clone the Repository from GitHub

If you want to use the source code version of the bot and possibly modify or extend it, we recommend cloning the repository using git. This makes it easier to update the project and manage changes.

To clone the repository, use:

```bash
git clone https://github.com/FinnWilden/Telegram-Survey-Bot.git
```

If git is not installed yet, you can find installation instructions here:

https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

If you do not want to use git, you can also download the latest source code as a ZIP file from the GitHub releases page and extract it to a directory of your choice.


## Next Step

[Configure the Telegram Survey Bot Tool](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Configure)