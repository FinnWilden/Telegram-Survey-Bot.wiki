## Goal of the Following Steps

Install Python and verify that it is correctly configured on your system so the bot can run properly.


## Python

### Install Python 3

To run the source code version of the bot, install Python 3.10 or newer. The current dependencies do not support Python 3.7.

Python installation packages for Windows or macOS can be downloaded from the [official Python website](https://www.python.org/downloads/).

On Ubuntu Server, install Python and the virtual-environment support:

```bash
sudo apt update
sudo apt install python3 python3-venv
```

Check that the installed version is 3.10 or newer:

```text
python3 --version
```

If your operating system provides an older version, install a newer Python version before continuing. On Windows, be sure to enable the option to add Python to PATH during installation.

## Clone the Repository from GitHub

Before installing the Python libraries, download the source code. This gives you the project folder containing `requirements.txt`.

If you have Git installed, run:

```bash
git clone https://github.com/FinnWilden/Telegram-Survey-Bot.git
```

If git is not installed yet, you can find installation instructions here:

https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

Alternatively, open the [project repository](https://github.com/FinnWilden/Telegram-Survey-Bot), select **Code**, then **Download ZIP**, and extract the ZIP file to a directory of your choice.

Open a terminal and navigate to the downloaded or cloned project folder.
```bash
cd path/to/your/project/repository
```
Make sure you are in the folder that contains `requirements.txt` and `bot.py` before continuing.

### Required Python Modules

#### What Is a Virtual Environment?

A virtual environment is a separate place for this project to keep its Python libraries. It is just a folder inside the project (named `.venv` in these instructions), not a separate computer or a full virtual machine.

Using one keeps the bot's required libraries separate from those used by other Python projects. This helps prevent version conflicts and avoids changing Python packages used by the operating system. On some Linux systems, installing packages directly into the system Python is blocked or discouraged.

For the source code version, we recommend creating and using a virtual environment whenever you install or run the bot. You do not need to set one up for the precompiled version.

On Windows, create and activate the environment:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On Linux or macOS, create and activate the environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Then, on Windows, Linux, or macOS, install the dependencies from the project folder:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The `requirements.txt` file specifies the required versions of [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot), [APScheduler](https://github.com/agronholm/apscheduler), and [PyYAML](https://pypi.org/project/PyYAML/). Install them through this file rather than installing the packages individually.


## Next Step

[Configure the Telegram Survey Bot Tool](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Configure)