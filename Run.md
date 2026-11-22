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
| `d` | **Dashboard:** number of participants in total and how many of them are active, finished or unsubscribed, time of the first and the latest registration, and the number of sent messages (start, daily and end links, other messages). With participant numbers switched on, it also shows how many numbers have been assigned and their length. |
| `p` | **Participants:** one row per participant with Telegram ID, participant number (if switched on), first and latest registration, status (active, finished or unsubscribed, see below), the answers given during subscription (condition, wake-up time, time difference to the computer running the bot), number of messages received and the time of the latest message. |
| `v` | **Delivery history:** the 100 most recent messages sent by the bot with time, Telegram ID and type (start link, daily link, end link, end reminder, other bot message). |
| `n` / `b` | Next / previous page in the participant and delivery views. |

The labels in the operator console are currently in German (for example `Teilnehmende` = participants, `Aktiv` / `Beendet` / `Abgemeldet` = active / finished / unsubscribed, `Nr.` = participant number, `Kond.` = condition, `Weckzeit` = wake-up time, `Versatz` = time difference).

Each participant has one of three statuses:
- **Aktiv (active):** subscribed, and survey links or an end survey reminder are still to come.
- **Beendet (finished):** subscribed, but all survey dates are over. The participant still counts as subscribed and cannot subscribe a second time.
- **Abgemeldet (unsubscribed):** the participant sent `/unsubscribe`.

Long tables are split into pages that fit the window height. In narrow windows, some columns of the participant view are hidden; the participant number, condition, wake-up time and time difference always stay visible. Make the window wider to see all columns.

The operator console is only shown when the bot runs in an interactive terminal. When the bot runs in the background, for example as a service on a server, it is not shown. The log file in the `log` folder is written in both cases.

> **NOTE:** Participants who unsubscribe remain in the participant view and in the database together with their message history. Registration and delivery times are only recorded from this version on; for older entries they are shown as `Unbekannt` (unknown).  
> **NOTE:** The database in the `db` folder contains pseudonymous Telegram IDs, study conditions, participant numbers and delivery times. Store and share it as carefully as other study data.


# Reset Participants or Start a New Study

The bot stores all participants and their survey dates in the file `db/userIdDb.db`. A participant stays registered until they unsubscribe, **even after all of their survey dates are over**; the operator console then shows them as `Beendet` (finished). If someone sends `/subscribe` again, for example because you used the same bot for an earlier test, they get the message that they are already subscribed.


## Re-register a Single Participant

The participant sends these two commands to the bot:

```
/unsubscribe
/subscribe
```

This removes their survey dates, and they go through the subscription again. The bot keeps their history, and they keep their participant number. You do not need to stop the bot for this.


## Start Again with an Empty Database

Use this after a test run and before the real study starts, or when you want to use the bot for a new study:

1. Stop the bot with `Ctrl + C`.
2. Open the `db` folder and **delete** the file `userIdDb.db`, or **move** it to another folder if you want to keep the data (for example the data of a finished study).
3. Start the bot again. It creates a new, empty database.

After that, nobody is registered any more, all participant numbers are free again, and the operator console starts from zero.

> **NOTE:** Never delete or move the database while the bot is running.  
> **NOTE:** The bot uses the `db` folder inside the folder from which it was started. Always start the bot from the same folder (the one that contains the `config` and `db` folders); otherwise it creates and uses a second database there.  
> **NOTE:** When the bot is restarted while survey dates are still open, it asks in the terminal whether to reschedule them. Answering `n` and then `y` to the second question unsubscribes everyone, so they can subscribe again. It does not delete the participant history and participant numbers; to start completely from zero, delete the database as described above.

## Next Step

[Add Participants](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Add-Participants)