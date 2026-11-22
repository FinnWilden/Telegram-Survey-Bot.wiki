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


# Operator Console

While the bot is running in a terminal window, a live overview of your study is shown below the log messages. It updates every two seconds, so you can follow who has joined and which survey links have been sent without opening the database.

> **NOTE:** The operator console is available in the source code version and from the next release after `v2.0.0`.

Switch between the views by pressing a single key (no Enter needed):

| Key | View |
|-----|------|
| `d` | **Dashboard:** number of participants in total and currently subscribed, time of the first and the latest registration, and the number of sent messages (start, daily and end links, other messages). With participant numbers switched on, it also shows how many numbers have been assigned and their length. |
| `p` | **Participants:** one row per participant with Telegram ID, participant number (if switched on), first and latest registration, status (subscribed or unsubscribed), the answers given during subscription (condition, wake-up time, time difference to the computer running the bot), number of messages received and the time of the latest message. |
| `v` | **Delivery history:** the 100 most recent messages sent by the bot with time, Telegram ID and type (start link, daily link, end link, end reminder, other bot message). |
| `n` / `b` | Next / previous page in the participant and delivery views. |

The labels in the operator console are currently in German (for example `Teilnehmende` = participants, `Aktiv` / `Abgemeldet` = subscribed / unsubscribed, `Nr.` = participant number, `Kond.` = condition, `Weckzeit` = wake-up time, `Versatz` = time difference).

Long tables are split into pages that fit the window height. In narrow windows, some columns of the participant view are hidden; the participant number, condition, wake-up time and time difference always stay visible. Make the window wider to see all columns.

The operator console is only shown when the bot runs in an interactive terminal. When the bot runs in the background, for example as a service on a server, it is not shown. The log file in the `log` folder is written in both cases.

> **NOTE:** Participants who unsubscribe remain in the participant view and in the database together with their message history. Registration and delivery times are only recorded from this version on; for older entries they are shown as `Unbekannt` (unknown).  
> **NOTE:** The database in the `db` folder contains pseudonymous Telegram IDs, study conditions, participant numbers and delivery times. Store and share it as carefully as other study data.

## Next Step

[Add Participants](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Add-Participants)