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

By default, the bot reads `config/config.yml` from the extracted folder next to the executable. This is a separate, editable file. To use a different YAML or JSON configuration file, pass its path as the first argument:

```bash
./Survey-Bot "/path/to/config.yml"
```

The bot can be terminated using the keyboard shortcut `Ctrl + C`.


## Windows

After completing the configuration, open PowerShell or Command Prompt in the extracted folder containing the `config` and `db` folders. Start the executable with:

```powershell
.\Survey-Bot.exe
```

By default, the bot reads `config/config.yml` from the extracted folder next to the executable. This is a separate, editable file. To use a different YAML or JSON configuration file, pass its path as the first argument:

```powershell
.\Survey-Bot.exe "C:\path\to\config.yml"
```

The bot can be terminated using the keyboard shortcut `Ctrl + C`.


## macOS

After completing the configuration, open Terminal and navigate to the extracted folder containing the `config` and `db` folders. Start the bot with:

```bash
./Survey-Bot
```

By default, the bot reads `config/config.yml` from the extracted folder next to the executable. This is a separate, editable file. To use a different YAML or JSON configuration file, pass its path as the first argument:

```bash
./Survey-Bot "/path/to/config.yml"
```

The macOS build is not code-signed or notarized. Gatekeeper may show a warning or block the application. This does not automatically mean the file is malicious; it means Apple has not verified the developer identity or notarized this build. Only run it if you trust where you obtained it.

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