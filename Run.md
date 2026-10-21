## Goal of the Following Steps

Start the Telegram Survey Bot and verify that it connects successfully to Telegram.


# Run the Telegram Survey Bot Tool

## Linux

After completing the configuration, open a terminal window and navigate to the extracted folder containing the `config` and `db` folders.

Make the `Survey-Bot` file executable using the following command:

```bash
sudo chmod +x Survey-Bot
```

Run the bot using:

```bash
./Survey-Bot
```

The bot can be terminated using the keyboard shortcut `Ctrl + C`.


## Windows & macOS

After completing the configuration, you can simply start the `Survey Bot.exe` file with a double-click.

The bot can be terminated using the keyboard shortcut `Ctrl + C`.


# Run the Telegram Survey Bot Source Code Version

After completing the configuration, open a terminal window and navigate to the extracted folder containing the `config` and `db` folders.


## macOS & Linux

Whenever you open a new terminal, activate the project's virtual environment first:

```bash
source .venv/bin/activate
```

Run the source code version using:

```bash
python3 bot.py
```


## Windows

Whenever you open a new terminal, activate the project's virtual environment first:

```powershell
.\.venv\Scripts\Activate.ps1
```

Run the source code version using:

```bash
python bot.py
```

The bot can be terminated using the keyboard shortcut `Ctrl + C`.

## Next Step

[Add Participants](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Add-Participants)