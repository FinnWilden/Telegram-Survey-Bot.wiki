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

> **NOTE:** The operator console is available from release `v3.0.0`.

Switch between the views by pressing a single key (no Enter needed):

| Key | View |
|-----|------|
| `d` | **Dashboard:** number of participants in total and how many of them are active, finished or unsubscribed, time of the first and the latest registration, and the number of sent messages (start, daily and end links, each also per survey, and other messages). With participant numbers switched on, it also shows how many numbers have been assigned and their length. |
| `p` | **Participants:** one row per participant with Telegram ID, participant number (if switched on), first and latest registration, status (active, finished or unsubscribed, see below), the answers given during subscription (condition, wake-up time, time difference to the computer running the bot), number of messages received and the time of the latest message. |
| `v` | **Delivery history:** the 100 most recent messages sent by the bot with time, Telegram ID and type with the name of the survey (for example `Daily link (morning)` = daily link of the survey "morning", `Reminder (end)` = reminder of the survey "end"). |
| `n` / `b` | Next / previous page in the participant and delivery views. |
| `u` | **New survey:** close the running survey and start a new one with the same config, for example after a test run. The bot asks for a confirmation first (`y` = yes, any other key = cancel). See [Start a New Survey from the Operator Console](#start-a-new-survey-from-the-operator-console). |
| `Ctrl + C` | Stop the bot. The bar at the bottom of the operator console always shows this. |

The operator console and the file `overview.txt` are in English. With `language: "de"` in the config file, they are in German, together with the default texts for the participants (see [[Texts|Configure#texts]]). The keys are the same in both languages; to confirm a new survey, both `y` and `j` (German *ja*) work. The log is always in English.

The time difference is only filled in with `useTimeZoneCalculation`, otherwise it shows `–`. `+1:00 h` means that the participant's clock is one hour ahead of the computer running the bot, `-1:00 h` that it is one hour behind, and `+0:00 h` that both clocks show the same time.

Each participant has one of three statuses:
- **Active:** subscribed, and survey links or reminders are still to come.
- **Finished:** subscribed, but all survey dates are over. The participant still counts as subscribed and cannot subscribe a second time.
- **Unsubscribed:** the participant sent `/unsubscribe`.

Long tables are split into pages that fit the window height. In narrow windows, some columns of the participant view are hidden; the participant number, condition, wake-up time and time difference always stay visible. Make the window wider to see all columns.

The operator console is only shown when the bot runs in an interactive terminal. When the bot runs in the background, for example as a service on a server, it is not shown. The log file in the `log` folder is written in both cases.

> **NOTE:** Participants who unsubscribe remain in the participant view and in the database together with their message history. Registration and delivery times are only recorded from this version on; for older entries they are shown as `Unknown`.  
> **NOTE:** The database in the `db` folder contains pseudonymous Telegram IDs, study conditions, participant numbers and delivery times. Store and share it as carefully as other study data.


# Overview Files

The information of the operator console is also written to files in the `export` folder (next to the `config`, `db` and `log` folders). You can open them at any time, also while the bot is running and when it runs without a terminal, for example on a server. The bot updates them every minute, when it starts and when it is stopped.

| File | Content |
|------|---------|
| `overview.txt` | The dashboard as text: participants (active, finished, unsubscribed), first and latest registration, sent messages by type and survey, participant numbers. Open with any text editor. |
| `participants.csv` | All participants, one row each: Telegram ID, participant number, status (`active`, `finished`, `unsubscribed`), first and latest registration, condition, wake-up time, time difference in minutes (for example `-60`: the participant's clock is one hour behind; empty without `useTimeZoneCalculation`), number of messages received and time of the latest message. |
| `deliveries.csv` | Every message the bot has sent, oldest first: time, Telegram ID, participant number, type (`start link`, `daily link`, `end link`, `reminder`, `bot message`) and the name of the survey (column `survey`, empty for other messages and for messages of versions before the `surveys` section). Unlike the console, this contains the complete history. |

The CSV files use `;` as separator and UTF-8 with BOM, so a double click opens them in Excel with separate columns and correct special characters. They can also be read with R (`read.csv2`), SPSS or Python.

> **NOTE:** Excel shows participant numbers without leading zeros (`04711` becomes `4711`). The file itself and the survey links contain the complete number.  
> **NOTE:** The bot overwrites these files. To edit or annotate them, work on a copy. If a file is open in Excel while the bot wants to update it, the bot skips it, writes a warning in the log, and updates it again once the file is closed.  
> **NOTE:** The files contain the same pseudonymous data as the database. Store and share them as carefully as other study data.  
> **NOTE:** The overview files are available from release `v3.0.0`.  
> **NOTE:** The overview files contain Telegram IDs and are meant for the person running the bot. For the analysis, use the [[files without Telegram IDs|Data-Analysis]] (in versions after `v3.0.0`).


# Detailed Log Output (Debug Mode)

By default, the terminal and the log file show what happens in your study: the bot starting and stopping, subscriptions and unsubscriptions, the answers given during subscription, every survey that is sent ("Sent daily survey 'morning' to ..."), warnings and errors.

If you need to find out why something did not work as expected, start the bot with the option `--debug` at the end:

```bash
python bot.py config/config.yml --debug
```

```powershell
.\Survey-Bot.exe config\config.yml --debug
```

The log then additionally shows internal steps, for example every attempt to reach Telegram while the connection is interrupted, every survey date that is scheduled when someone subscribes, and when each scheduled job starts and finishes. This produces many more lines; use it for troubleshooting, not for normal operation.

> **NOTE:** The debug mode is available from release `v3.0.0`.  
> **NOTE:** The bot token is never written to the log, also not in debug mode.


# Restarting the Bot

You can stop the bot at any time with `Ctrl + C` and start it again later, for example after a computer restart, a power or internet outage, or after changing texts in the config file. All participants and their survey dates are stored in the database, so a study can continue after a restart.

When the bot starts, it checks the database for survey dates and reminders that are still to be sent. If there are any, it asks in the terminal:

```
--------------!!!!!!!     WARNING      !!!!!!!--------------

Found 12 open survey dates. Do you want to reschedule them?
[y/n]:
```

Type `y` or `n` and press Enter:

- **`y` (normal case):** All open survey dates and reminders are scheduled again, and the study continues as planned. Choose this whenever you restart the bot during a running study.
- **`n`:** Nothing is scheduled again, and the bot asks a second question:

  ```
  Should the date entries be removed from the database?
  If not, all previously subscribed users cannot subscribe to the bot again.
  ```

  - `y` unsubscribes all participants, so they can subscribe again. Their history and participant numbers stay in the database (to start completely from zero, see [Start a New Survey from the Operator Console](#start-a-new-survey-from-the-operator-console)).
  - `n` leaves everything as it is. The participants stay registered, but they receive no more survey links.

If there are no open survey dates, the bot starts without asking. Links that were already sent are never sent again by a restart.

If the computer has no internet connection when the bot starts, for example because it was just restarted and the Wi-Fi is not ready yet, the bot explains this in a warning and keeps trying. As soon as the connection works, it writes *"Connected to Telegram."* and starts as usual; you do not have to start it again. `Ctrl + C` stops the waiting. A wrong bot token still ends the start with an error message.

Link deletions are restored as well: links that became due while the bot was stopped are deleted right after the start, as long as they were sent less than 48 hours ago (see [[Link Deletion|Configure#link-deletion]]).

What a restart does **not** restore:

- **Messages that became due too long ago:** Survey links and reminders that became due while the bot was stopped are sent right after the start if they are at most 15 minutes late (adjustable, see [[Late Survey Links|Configure#late-survey-links]]). Older ones are not sent any more; the bot lists them in a warning such as *"While the bot was not running, survey links or reminders became due ... They are not sent any more: link of 'morning' (12)."* Keep the downtime short during a running study.
- **Config changes do not move existing dates:** The survey dates of a participant are calculated once, when they subscribe. If you change dates, times or delays in the config file, this only affects participants who subscribe afterwards.
- **Dates of renamed or removed surveys are not sent:** Survey dates and reminders are stored with the name of their survey. If a survey is no longer in the config under that name, its dates are skipped, and the bot writes a warning such as *"3 stored survey date(s) or reminder(s) belong to surveys that are not in the config, so they are not sent: 'lunch' (3)."* Keep the survey names unchanged during a running study.

> **NOTE:** Version `1.0` of the bot could not restore survey dates after a restart. Up to release `v2.0.0`, an end survey reminder that was still pending during a restart was sent as a second end survey link instead of the question "have you already participated?". This is fixed in release `v3.0.0`.  
> **NOTE:** When you start a version after `v3.0.0` with an older database, the bot converts the database once and saves a copy of the old one as `db/userIdDb_before_update_<date>_<time>.db`.  
> **NOTE:** Waiting for the connection is available from release `v3.0.0`. Before, the bot stopped when it could not reach Telegram at the start.  
> **NOTE:** If the bot runs in the background without a terminal (for example as a service on a server), nobody can answer. The bot then answers `y` automatically and schedules all open dates again; it never deletes anything without an explicit answer. Up to release `v2.0.0`, the bot stopped with an error in this situation.


# Reset Participants or Start a New Study

The bot stores all participants and their survey dates in the file `db/userIdDb.db`. A participant stays registered until they unsubscribe, **even after all of their survey dates are over**; the operator console then shows them as `Beendet` (finished). If someone sends `/subscribe` again, for example because you used the same bot for an earlier test, they get the message that they are already subscribed.


## Re-register a Single Participant

The participant sends these two commands to the bot:

```
/unsubscribe
/subscribe
```

Survey dates that were still to come are marked as cancelled, and the participant goes through the subscription again. Nothing is deleted: the history stays, and they keep their participant number. You do not need to stop the bot for this.


## Start a New Survey from the Operator Console

Use this after a test run and before the real study starts, or when you want to use the bot for a new survey. The bot keeps running; you do not need to stop it.

> **NOTE:** This function is available from release `v3.0.0`.

1. Press `u` in the operator console.
2. The bot shows what will happen, including how many participants are still active. Press `y` to confirm, or any other key to cancel.

Then the bot:
- saves the complete database as `db/userIdDb_closed_<date>_<time>.db`, for example `db/userIdDb_closed_2026-11-23_14-05.db`,
- saves the overview files of the old survey in the folder `export/closed_<date>_<time>/`, and in versions after `v3.0.0` also the [[files for the data analysis|Data-Analysis]] in its folder `analysis`,
- continues with an empty database: nobody is registered any more, all planned survey dates and reminders of the old survey are removed, and the operator console starts from zero,
- lets everyone subscribe again with `/subscribe`; participant numbers are assigned anew.

The config file is not changed, so the new survey uses the same settings. Survey links of the old survey that are planned for deletion are still deleted on time.

> **NOTE:** To delete these links, the bot remembers the messages of the old survey together with the Telegram ID. In versions after `v3.0.0`, it forgets them 48 hours after they were sent, because Telegram then no longer allows deleting them.  
> **NOTE:** Participants who are still active in the old survey get no further links or reminders after this step. Only use it when the old survey is over or was a test.  
> **NOTE:** Participant numbers start again from scratch, so a number of the old survey can be given to someone else in the new survey. If both surveys use the same survey links (for example the same SoSci Survey questionnaire), keep this in mind when you analyse the data; the saved database contains the numbers of the old survey.  
> **NOTE:** If something goes wrong while saving (for example a full disk), the bot shows the error and the old survey continues unchanged.

To use a saved survey again, stop the bot, rename the current `db/userIdDb.db` and rename the saved file back to `userIdDb.db`.


## Start Again with an Empty Database (Manually)

If the operator console is not available, for example because the bot runs as a service on a server, you can do the same by hand:

1. Stop the bot with `Ctrl + C`.
2. Open the `db` folder and **delete** the file `userIdDb.db`, or **move** it to another folder if you want to keep the data (for example the data of a finished study).
3. Start the bot again. It creates a new, empty database.

After that, nobody is registered any more, all participant numbers are free again, and the operator console starts from zero.

> **NOTE:** Never delete or move the database while the bot is running.  
> **NOTE:** The bot uses the `db` folder inside the folder from which it was started. Always start the bot from the same folder (the one that contains the `config` and `db` folders); otherwise it creates and uses a second database there.  
> **NOTE:** When the bot is restarted while survey dates are still open, it asks in the terminal whether to reschedule them (see [Restarting the Bot](#restarting-the-bot)). Answering `n` and then `y` to the second question unsubscribes everyone, so they can subscribe again. It does not delete the participant history and participant numbers; to start completely from zero, use `u` in the operator console or delete the database as described above.

## Next Step

[Add Participants](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Add-Participants)
