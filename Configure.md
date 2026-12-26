## Goal of the Following Steps

Configure the Telegram Survey Bot Tool settings, study parameters, and Telegram connection settings for your study.


# Configure the Telegram Survey Bot Tool

> **NOTE:** This page describes the newest version of the bot in the source code (branch `main`). It has more settings than the download of `v3.0.0`. What `v3.0.0` does not have yet is marked with ¹ in the tables and with a note in the text. `v3.0.0` reports these settings as unknown.

## The Config Wizard

> **NOTE:** Available in versions after `v3.0.0`.

The easiest way to create the config file is the config wizard. It is available in English and German.

1. Open the folder `config` of the bot and double-click `config-wizard.html`. The page opens in your browser. It works without the internet and never sends your bot token anywhere.
2. Go through the steps *Study*, *Surveys*, *Groups and numbers*, *Texts* and *More*. You can skip everything you do not need.
3. *Check and save* shows errors, an example schedule for one participant and example links. Compare them with your study plan.
4. Save the file as `config.yml` and replace the one in the folder `config`. The browser usually saves it in your *Downloads* folder.

To change a config later, use *Open config.yml*. Comments in the file are not kept.

> **NOTE:** The file contains your bot token. Do not send it to anybody and do not upload it to a public place.


## The Config File

To configure the survey bot, edit the `config.yml` file located in the `config` folder using a text editor of your choice. The bot also supports `config.yaml` and `config.json`, but uses `config.yml` first if more than one of these files is present.

Here are some examples for different operating systems:

- **Linux:** Open a terminal and navigate to the folder containing the config directory. Then use commands such as `nano config/config.yml`, `vim config/config.yml`, or graphical editors such as `gedit config/config.yml` or VS Code with `code config/config.yml`.

- **macOS:** Use the built-in TextEdit application by right-clicking the file in Finder and selecting **Open With → TextEdit**, or use editors such as VS Code (`code config/config.yml`) or Sublime Text.

- **Windows:** Use Notepad by right-clicking the file and selecting **Open With → Notepad**, or use editors such as Notepad++ (`notepad++ config\config.yml`) or VS Code (`code config\config.yml`).

The recommended config file is written in [YAML](https://yaml.org/). Keep the indentation as shown in the examples; YAML uses indentation to represent nested settings.

The following data types are used:

| Name    | Allowed Values                                |
|---------|-----------------------------------------------|
| String  | Text, for example `"your value"`              |
| Integer | Numerical values such as `1` or `42`          |
| Boolean | `true` or `false`                             |
| List    | Items beginning with `-`, or values in `[]`   |

> **NOTE:** To extend a list written on multiple lines, add another indented line beginning with `-`. For a list written inside `[]`, add a comma followed by the new value.

> **NOTE:** This page describes the config format with the `surveys` section, which is available from release `v3.0.0`. Config files of older versions are no longer read; see [[Config Files of Older Versions|Configure#config-files-of-older-versions]].


## Required and Optional Settings

A config file only needs the bot token, the subscription period and the surveys. This is a complete config:

```yaml
api_token: "<your bot api token>"

subscription_start_date: "2027-03-01 08:00"
subscription_deadline: "2027-03-14 20:00"

surveys:
  start:
    - name: "start"
      url: "https://www.surveysite.com/start"
      message: "Thank you for subscribing! Please fill out the start survey."
  daily:
    - name: "daily"
      url: "https://www.surveysite.com/daily"
      message: "Hi there, it is time for a short survey."
      schedule:
        surveyDays: "1-7"
        times: ["10:00", "18:00"]
```

All other settings are optional. Additional features are off until you switch them on, so you only write the settings of the features you use:

| Setting | Without it (default value) | More |
|---------|----------------------------|------|
| `language` | `"en"`: the texts you do not write yourself are in English | [Texts](#texts) |
| `texts` | the default texts | [Texts](#texts) |
| `help` | `/help` is on and lists the commands | [Help Command](#help-command) |
| `useTimeZoneCalculation` | `false`: all times are on the computer's clock | [General Fields](#general-fields) |
| `urlTemplate` ¹ | every survey needs its own `url` | [One URL for All Surveys](#one-url-for-all-surveys) |
| `participantNumberDigits` | `5`; no leading zeros with `participantNumberStart` | [Participant Numbers](#participant-numbers-in-survey-links) |
| `participantNumberStart` ¹ | random numbers | [Consecutive Numbers](#consecutive-numbers) |
| `participantNumberPrefix` ¹ | no text in front of the number | [Consecutive Numbers](#consecutive-numbers) |
| `maxParticipants` ¹ | no limit | [Participant Limit](#participant-limit) |
| `conditions` ¹ | one condition, or as many as the URL lists have | [Conditions](#conditions) |
| `withinCodes` ¹ | the bot invents the codes | [Randomisation Within the Person](#randomisation-within-the-person) |
| `randomisationSeed` ¹ | different draws every time | only for tests |
| `problemReports` ¹ | participants cannot report problems | [Problem Reports](#problem-reports) |
| `analysisExport` ¹ | no automatic export and no command `/export`; the files can still be written with `--export` | [[Data Analysis|Data-Analysis]] |
| `maxSendDelayMinutes` | `15` | [Late Survey Links](#late-survey-links) |
| `deleteOldLinksBeforeNewLink` | `false`: older links stay when a new one comes | [Only Show the Newest Link](#only-show-the-newest-link) |
| `deleteSubscriptionSetupMessages` | `false`: the questions of the subscription stay in the chat | [Link Deletion](#link-deletion) |
| `linkDeletion` of a survey | the link stays in the chat | [Link Deletion](#link-deletion) |
| `reminder` of a survey | no reminder | [Reminders](#reminders) |
| `surveyCommand` of a survey | `false`; without any survey that has it, `/survey` is off | [Survey Command](#survey-command) |
| `randomTimeShiftMinutes` of a schedule | `0`: exactly on time | [Randomize Survey Times](#randomize-survey-times) |
| `weekdays` and `countOnlyMatchingDays` of a schedule ¹ | every day of the week; all days count | [Weekdays and Working Days](#weekdays-and-working-days) |

¹ In versions after `v3.0.0`.

> **NOTE:** The bot does not start if the config contains a setting it does not know, for example because of a typo. It names the setting and suggests the right name: *"The config file config/config.yml contains an unknown setting: 'useTimezoneCalculation' (did you mean 'useTimeZoneCalculation'?)."* A typo therefore never leads to the default value without you noticing.  
> **NOTE:** To use a default value, remove the whole line. A setting without a value, such as `maxSendDelayMinutes:`, is reported as an error.  
> **NOTE:** Config files that contain all settings still work without changes, also with settings that are [no longer needed](#settings-that-are-no-longer-needed). Leaving out settings is possible from release `v3.0.0`; before, most of them were required.


## Errors in the Config

> **NOTE:** Available in versions after `v3.0.0`. `v3.0.0` describes the errors without a code and a line.

If the config contains errors, the bot does not start. It lists all errors with a code, the line in the file and how to fix them, for example:

```text
E353 (line 21): Survey 'daily' in 'surveys.daily': 'schedule.times' contains '25:00', which is not a time in the format "HH:MM".
```

Codes with `E` are errors. Codes with `W` are hints: the bot runs, but something may not work as you expect. [[Error Messages]] explains every code.

> **NOTE:** Some errors only appear after you have corrected the first ones.


## General Fields

```yaml
api_token: "<your bot api token>"
# optional, only if you need it:
useTimeZoneCalculation: true
# rest of the file...
```

In the `api_token` field, you must insert the bot API token as a `String`. You receive this token from the BotFather. The script uses this token to communicate with your Telegram bot account.

With `useTimeZoneCalculation: true`, the bot asks participants for their current date and time during the subscription (text `subscribe_timezone`) and sends all surveys at the times on the participant's own clock: a survey for `09:00` comes at 09:00 on every participant's clock, wherever they are. Wake-up times, fixed `dates` and the days after the subscription (`surveyDays`) also count on the participant's clock. Without this setting, all times are on the clock of the computer running the bot. The subscription period (`subscription_start_date`, `subscription_deadline`) is always on the computer's clock.

`useTimeZoneCalculation` is a `Boolean` value. Without it, it is `false`.

> **NOTE:** If the date and time a participant enters differ from the computer's clock by 5 minutes or less, the bot treats both clocks as the same. The bot stores the time difference once, at the subscription. If the clocks of the participant and the computer switch to or from daylight saving time on different dates, the surveys come one hour off during that period.

> **NOTE:** Up to release `v2.0.0`, the time zone calculation shifted the surveys in the wrong direction: a participant one hour ahead got a survey for `09:00` at `11:00` on their clock, and a participant one hour behind got it two hours too early or, if that time had already passed, not at all. This is fixed in release `v3.0.0`.

> **NOTE:** The field `surveyCommandEnabled` no longer exists. The `/survey` command is switched on at the daily survey whose link it sends, see [[Survey Command|Configure#survey-command]].


## Subscription Period

```yaml
# rest of the file...
subscription_start_date: "2027-03-01 08:00"
subscription_deadline: "2027-03-14 20:00"
# rest of the file...
```

The `subscription_start_date` and `subscription_deadline` fields define the registration period. During this period, participants can subscribe to the bot using the `/subscribe` command. After subscribing, participants receive the links of the start surveys.

> **NOTE:** These timestamps must be entered in the format `YYYY-mm-dd HH:MM`.


## Late Survey Links

If a survey link or reminder cannot be sent on time, the bot sends it as soon as possible, but at most 15 minutes late. This happens for example when the internet connection is interrupted, when Telegram asks the bot to send more slowly, when the computer was asleep, or when the bot was being restarted.

You only need a setting if you want a different limit:

```yaml
# rest of the file...
maxSendDelayMinutes: 30
# rest of the file...
```

`maxSendDelayMinutes` is the number of minutes a survey link or reminder may be late, a whole number of `1` or more. Without this field, the limit is `15`.

- After a network problem, the bot tries again every 30 seconds, and only for the participants who have not received the message yet.
- During an interruption, the log says once *"No connection to Telegram since 17:18. The bot keeps trying ..."*, names every survey that is waiting, and says when the connection is back. You do not have to do anything as long as the interruption is shorter than the limit.
- When the limit is over, the link is not sent any more, and the log says which survey and which participants were affected: *"The daily survey 'morning' planned for 2027-03-02-08:30 was not sent to 2 participant(s) ..."*
- If a participant has blocked the bot, the bot does not try again.
- If a survey has `randomTimeShiftMinutes`, the limit counts from the latest possible send time: a survey planned for `10:00` with a shift of `10` and a limit of `15` is sent until `10:25` at the latest.

Choose a limit that fits your study. For momentary assessments, a link that arrives much later no longer measures the intended moment. For a diary in the evening, `60` or more can be fine. If the limit is longer than the time between two surveys, participants can receive several links at once after an outage.

> **NOTE:** If the connection breaks at the exact moment a message is delivered, the bot may not learn that it arrived and sends it a second time. This is rare; the second link belongs to the same survey and carries the same participant number.  
> **NOTE:** This applies to all survey links and to reminders. Other messages the bot sends in direct reply to a participant are not repeated. In `v3.0.0`, the links of the start surveys are not repeated either.  
> **NOTE:** `v3.0.0` does not summarise an interruption: it writes errors such as *"Update None caused error httpx.ConnectError"* for every attempt. They mean the same, and the links are still sent afterwards.  
> **NOTE:** This setting is available from release `v3.0.0`. Before, a link was lost for everyone if it was more than one second late, and was not tried again after a network problem.


## Surveys

All surveys of your study are defined in the `surveys` section. It has three groups:

- `start`: start surveys, sent right after the subscription, in the order in which they are written
- `daily`: daily surveys, sent on the days and at the times of their schedule
- `end`: end surveys, set up like daily surveys, for the last survey or surveys of the study

Each group can contain as many surveys as you need. Every survey begins with `- name:`:

```yaml
# rest of the file...
surveys:

  start:
    - name: "start"
      url: "https://www.surveysite.com/start?id={participant}"
      message: "Thanks for subscribing! Please fill out the start survey."

  daily:
    - name: "morning"
      url: "https://www.surveysite.com/morning?id={participant}"
      message: "Good morning, it is time for the morning survey."
      schedule:
        surveyDays: "1-7"
        delayMinutesAfterWakeup: 30
      linkDeletion:
        deleteAtNewLink: true
        deleteDelayMinutes: 60
      surveyCommand: true

    - name: "evening"
      url: "https://www.surveysite.com/evening?id={participant}"
      message: "Good evening, how was your day?"
      schedule:
        surveyDays: "1-7"
        times: ["20:30"]

  end:
    - name: "end"
      url: "https://www.surveysite.com/end?id={participant}"
      message: "Hi, it is time for the end survey."
      schedule:
        dates: ["2027-03-25"]
        times: ["18:00"]
      reminder:
        delayHours: 24
        message: "Have you already filled out the end survey?"
# rest of the file...
```

Every survey has these fields:

| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | A unique name of the survey, for example `"morning"`. It may contain letters, digits, `-` and `_` (at most 40 characters). It is shown in the log, in the operator console and in the export files, so you can see which survey was sent. |
| `url` | yes, or a [`urlTemplate`](#one-url-for-all-surveys) ¹ | The link to the survey. A single URL is used for every condition; a list contains one URL per condition, see [Survey URLs](#survey-urls). |
| `message` | yes | The text that is sent together with the link. |
| `schedule` | daily and end surveys | When the survey is sent, see [Schedule](#schedule-of-daily-and-end-surveys). Start surveys have no schedule. |
| `linkDeletion` | no | When the link is deleted again, see [Link Deletion](#link-deletion). Without it, the link stays in the chat. |
| `reminder` | no | A question whether the survey was filled out, see [Reminders](#reminders). Without it, there is no reminder. |
| `surveyCommand` | no | Daily surveys only: `true` makes `/survey` send this survey's link, see [Survey Command](#survey-command). |
| `randomisation` ¹ | no | Daily surveys only: a random draw at every date, see [Randomisation Within the Person](#randomisation-within-the-person). |

¹ In versions after `v3.0.0`.

> **NOTE:** At least one start survey and at least one daily or end survey are needed. No two surveys may have the same name, also not in different groups. When something is wrong, the bot does not start and names the survey, for example *"Survey 'morning' in 'surveys.daily': 'schedule.times' contains '9:00', which is not a time in the format "HH:MM"."*

> **NOTE:** Keep the name of a survey while participants are running. Survey dates and reminders are stored with the name; if you rename or remove a survey, its stored dates are no longer sent, and the bot names them in the log when it starts.


### Schedule of Daily and End Surveys

Every daily and end survey has its own `schedule`. It decides on which **days** and at which **times** the survey is sent. Days and times are configured independently, so each survey can use its own time model.

**Days.** With `surveyDays`, the survey days are counted from the subscription of each participant:

```yaml
      schedule:
        surveyDays: [1, 2, 5]
```

A participant who subscribes on `2027-03-01` receives this survey on `2027-03-02`, `2027-03-03` and `2027-03-06`. `0` is the day of the subscription, `1` the following day.

For many days in a row, write a range instead of a list, in quotes. Several ranges and single days are separated by commas:

```yaml
        surveyDays: "1-28"          # every day for four weeks
        surveyDays: "1-5, 8-12"     # five days, a break of two days, five days
        surveyDays: "1-7, 14, 21"   # one week, then twice with a week in between
```

With `dates`, the survey is sent on fixed dates, the same for all participants:

```yaml
      schedule:
        dates: ["2027-03-23", "2027-03-24"]
```

**Times.** With `times`, the survey is sent at fixed times, the same on every survey day:

```yaml
        times: ["10:00", "13:15", "18:00"]
```

With `delayMinutesAfterWakeup`, the times are calculated from the wake-up time each participant enters when subscribing:

```yaml
        delayMinutesAfterWakeup: [30, 150, 420]
```

A participant entering `08:00` as the wake-up time receives this survey at `08:30`, `10:30` and `15:00` on every survey day. Each number counts from the wake-up time, not from the survey before. For one survey a day, a single number is enough: `delayMinutesAfterWakeup: 30`.

The four combinations:

| | `times` | `delayMinutesAfterWakeup` |
|---|---|---|
| **`dates`** | Fixed `dates` at fixed `times` | Fixed `dates` at times after the wake-up time |
| **`surveyDays`** | `surveyDays` after the subscription at fixed `times` | `surveyDays` after the subscription at times after the wake-up time |

> **NOTE:** Dates must be entered in the format `YYYY-mm-dd`, times in the format `HH:MM` and in quotes, for example `"09:00"`.  
> **NOTE:** The bot asks for the wake-up time only if at least one survey uses `delayMinutesAfterWakeup`.  
> **NOTE:** Every schedule needs either `surveyDays` or `dates`, and either `times`, `delayMinutesAfterWakeup` or [`delayMinutesAfterWorkStart`](#weekdays-and-working-days). If several or none of them are there, the bot does not start and names the survey.  
> **NOTE:** `times` apply to every survey day of the survey. If a survey should come at different times on different days, add it twice under two names, for example `"weekdayMorning"` with `surveyDays: "1-5"` and `"weekendMorning"` with `surveyDays: "6-7"`. Both can use the same URL.  
> **NOTE:** The time zone calculation applies to every combination.


### Weekdays and Working Days

> **NOTE:** Available in versions after `v3.0.0`.

**The same weekdays for everybody:**

```yaml
      schedule:
        surveyDays: "1-14"
        weekdays: "Mon-Fri"        # or "Mon, Wed, Fri", or ["Mon", "Wed", "Fri"]
        times: ["10:00"]
```

**Each participant's own working days:**

```yaml
      schedule:
        surveyDays: "1-14"
        weekdays: "workingDays"
        delayMinutesAfterWorkStart: [60, 240]     # 1 and 4 hours after the start of work
```

When subscribing, participants tap their working days on buttons and enter the time at which they usually start work. The bot asks only what your surveys use: the days for `weekdays: "workingDays"`, the time for `delayMinutesAfterWorkStart`. You can combine both freely with the other settings, e.g. working days with fixed `times`.

**How days are counted**

| | `surveyDays: "1-10"` with `weekdays: "Mon-Fri"`, subscribed on a Friday |
|---|---|
| default | 10 calendar days from Saturday to Monday of the week after next; surveys on the 6 days from Monday to Friday among them |
| `countOnlyMatchingDays: true` | surveys on 10 days, Monday to Friday of the next two weeks |

Day 0 is always the day of the subscription.

> **NOTE:** With `countOnlyMatchingDays`, the study takes longer than the number of days. Give the end survey the same `weekdays` and `countOnlyMatchingDays: true` as the daily survey, and the next number as its day (here `surveyDays: [11]`). Otherwise it can come too early; the bot shows a warning.  
> **NOTE:** A random shift (`randomTimeShiftMinutes`) must not change the order of the surveys, or move one before the start of work or to another day. If it is too large, the bot does not start and tells you which value is possible.  
> **NOTE:** The bot does not know holidays, vacations or sick days. A survey after midnight belongs to the day on which the shift started.

The settings of the schedule:

| Setting | Meaning |
|---------|---------|
| `weekdays` | Only on these weekdays, or on the participant's `"workingDays"` |
| `countOnlyMatchingDays` | `true`: `surveyDays` counts only the days that match `weekdays` |
| `delayMinutesAfterWorkStart` | Minutes after the usual start of work: a number, or a list for several surveys a day. 0 is the start of work itself |


### Randomize Survey Times

```yaml
      schedule:
        # ...days and times...
        randomTimeShiftMinutes: 10
```

With `randomTimeShiftMinutes`, a survey is sent at a random time around its scheduled time. If it is set to `10` and the scheduled time is `10:00`, the survey is sent randomly between `09:50` and `10:10`. Without the field or with `0`, the survey is sent exactly on time.

The random time is drawn once for each scheduled time, not for each participant: all participants who are due at the same time get the survey at the same random moment. Participants with different times, for example because they entered different wake-up times, each get their own random time.

The random shift never moves a survey into the past. If a participant subscribes shortly before a survey, it comes at the earliest about one minute after the subscription: for example, a survey planned 3 minutes after the subscription with `randomTimeShiftMinutes: 10` is sent between 1 and 13 minutes after the subscription.

> **NOTE:** Only whole numbers of `0` or more are allowed. Time randomization works both with and without time calculation, and each survey has its own value.

> **NOTE:** Up to release `v2.0.0`, surveys were only shifted to later times, by 0 to `randomTimeShiftMinutes` minutes. This is fixed in release `v3.0.0`.


### Several Surveys per Day

There are two ways to send several surveys a day.

**Variant A: the same link several times a day.** Write ONE survey with several times. With fixed times, list them in `times`; with the wake-up time, list the minutes in `delayMinutesAfterWakeup`, for example `[30, 150, 420]`:

```yaml
  daily:
    - name: "ema"
      url: "https://www.surveysite.com/ema?id={participant}"
      message: "How are you right now?"
      schedule:
        surveyDays: "1-7"
        times: ["10:00", "14:00", "18:00"]
```

Every participant receives the same link (with their own participant number) at `10:00`, `14:00` and `18:00`.

**Variant B: a different link for each survey of the day.** Write SEVERAL surveys, each with its own URL, message and schedule:

```yaml
  daily:
    - name: "morning"
      url: "https://www.surveysite.com/morning?id={participant}"
      message: "Good morning!"
      schedule:
        surveyDays: "1-7"
        delayMinutesAfterWakeup: 30
    - name: "evening"
      url: "https://www.surveysite.com/evening?id={participant}"
      message: "Good evening!"
      schedule:
        surveyDays: "1-7"
        times: ["20:30"]
```

Both variants can be combined, for example a morning survey once a day and a short survey twice a day. Two surveys may also be scheduled at the same time; then both links are sent.

> **NOTE:** Several end surveys work the same way. They replace the former `end_url_distribution`: if you need a different end link on different end days or times, add one end survey for each.


### Survey Command

```yaml
  daily:
    - name: "morning"
      # ...url, message, schedule...
      surveyCommand: true
```

With `surveyCommand: true` at a daily survey, participants can request that survey's link themselves by entering the `/survey` command in the bot chat. The link is sent with the text `survey_reply` (see [[Texts|Configure#texts]]). Only one daily survey can have `surveyCommand: true`. If no survey has it, the `/survey` command is switched off and not listed in the help text.


### Reminders

```yaml
  end:
    - name: "end"
      # ...url, message, schedule...
      reminder:
        delayHours: 24
        message: "Have you already filled out the end survey?"
```

Every survey, start, daily or end, can have its own reminder: write a `reminder` block at the survey. `delayHours` hours after the link was sent, the bot asks the participants with `message` whether they have already completed the survey. If a participant selects `"No"`, the link of that survey is sent again; `"Yes"` only removes the question.

[[images/endsurveyreminder.PNG]]

The button labels are the same for every reminder and are set with `reminderYes` and `reminderNo` in the `texts` section.

> **NOTE:** For a shorter time, write `delayMinutes` instead of `delayHours`, e.g. `delayMinutes: 30`. Available in versions after `v3.0.0`.  
> **NOTE:** `delayHours` or `delayMinutes` (a whole number, at least `1`) is required. Without `message`, the bot asks *"Have you already filled out the survey?"*, or the same question in German with `language: "de"`.  
> **NOTE:** To switch a reminder off without deleting its settings, add `enabled: false` to the block.  
> **NOTE:** Reminders are stored in the database and are planned again after a restart.  
> **NOTE:** Participants who unsubscribe after receiving a link get no reminder for it. Up to release `v2.0.0`, a reminder that was already planned still arrived; this is fixed in release `v3.0.0`.


## Link Deletion

Each survey decides with its own `linkDeletion` when its link disappears from the chat:

```yaml
  start:
    - name: "start"
      # ...url, message...
      linkDeletion:
        deleteAtSubscriptionDeadline: true
        deleteDelayMinutes: 240

  daily:
    - name: "morning"
      # ...url, message, schedule...
      linkDeletion:
        deleteAtNewLink: true
        deleteDelayMinutes: 60
```

| Field | Surveys | Description |
|-------|---------|-------------|
| `deleteAtSubscriptionDeadline` | start | The link is deleted at the subscription deadline. |
| `deleteAtNewLink` | daily and end | The link is deleted when the next link **of the same survey** is sent. Links of other surveys do not delete it. |
| `deleteDelayMinutes` | all | The link is deleted this many minutes after sending. Without this field or with `0`, it is not deleted after a fixed time. |

All fields are optional. Write only those you need; without any of them, the link stays in the chat.

> **NOTE:** If you use several of these settings, the first event that occurs triggers the deletion.

Two more settings apply to the whole study. They are written outside of `surveys`, without indentation:

```yaml
deleteSubscriptionSetupMessages: true
deleteOldLinksBeforeNewLink: true
```

Both are `false` when they are left out. With `deleteSubscriptionSetupMessages: true`, the subscription questions and the participant's answers (for example the wake-up time, including mistyped answers the bot asked again for) are deleted right after the last answer, before the start links are sent. Otherwise they are deleted at the subscription deadline if a start survey has `deleteAtSubscriptionDeadline: true`. `deleteOldLinksBeforeNewLink` is described in the next section.

> **NOTE:** Up to release `v2.0.0`, only the questions and mistyped answers were deleted; the valid answers stayed in the chat. This is fixed in release `v3.0.0`.


### Only Show the Newest Link

With the settings above, a link can still be visible when the next link arrives. For example, a start link that is deleted 4 hours after sending is still shown when the first daily link comes 1 hour later, or a morning link with `deleteAtNewLink` stays until the next morning and is still shown when the evening link arrives. Sometimes this is intended; often it is not.

To make sure that participants only ever see the newest link, set:

```yaml
deleteOldLinksBeforeNewLink: true
```

Then, right before a new survey link is sent to a participant, the bot deletes all of their older survey links that are still shown, of every survey. This also applies to links sent with `/survey` and to the links that are sent again after answering "No" to a reminder. The start links of the subscription are sent together and do not delete each other. The `linkDeletion` settings of the surveys still apply in addition: `deleteDelayMinutes` can delete a link earlier, for example when there are several hours between two links.

> **NOTE:** The bot checks your settings when it starts. If a link would still be shown when the next one arrives, it writes a warning such as *"Survey links overlap: ... start survey 'start' -> daily survey 'morning': the link is deleted 20 min after sending, the next link comes after 3 min"*. It names every pair of surveys it found. If the overlap is intended, you can ignore the warning; otherwise switch on `deleteOldLinksBeforeNewLink` or shorten the delays. If a survey uses `delayMinutesAfterWakeup`, the bot assumes that a participant subscribes at the wake-up time they enter; otherwise the subscription time is not known in advance, so the start links are not checked. Random time shifts are not included.


### Reliable Deletion, Also After a Restart

The bot stores in its database when each link is to be deleted, and checks every 30 seconds for links that are due. A link is therefore deleted at most about 30 seconds after its time. If the bot was stopped or crashed in the meantime, it deletes all links that became due during that time right after it starts again. Planned deletions also still happen when a participant unsubscribes.

The log shows how many links of which survey were deleted (after `v3.0.0`), e.g. *"Deleted 3 survey link(s) from the chat: 'morning' (2), 'final' (1)"*. The time of each deletion is in the column `link_deleted_at` of the exported file `prompts.csv`.

> **NOTE:** **Telegram only allows bots to delete messages within 48 hours after sending them.** Links that are older can no longer be deleted and remain visible to the participant. This affects:
> - delays of 2880 minutes (48 hours) or more in `deleteDelayMinutes`,
> - start links sent more than 48 hours before the subscription deadline,
> - links that became due while the bot was stopped for a longer time.
>
> The bot warns about the first two cases in the log when it starts, and reports links that could not be deleted because of their age with a warning such as *"3 message(s) could not be deleted because they were sent more than 48 hours ago"*.

> **NOTE:** Up to release `v2.0.0`, timed deletions were only kept in memory and were lost when the bot was restarted, and deleting at the subscription deadline did not delete the start links. Both are fixed in release `v3.0.0`.


## Survey URLs

```yaml
# rest of the file...
surveys:
  start:
    - name: "start"
      url: "https://www.surveysite.com/start?id={participant}"
      # ...
  daily:
    - name: "daily"
      url: "https://www.surveysite.com/daily?id={participant}"
      # ...
# rest of the file...
```

Every survey has its own `url`. One URL per survey is enough for a study with a single condition.


### One URL for All Surveys

> **NOTE:** Available in versions after `v3.0.0`.

If the links of your surveys only differ in the name of the survey, write one `urlTemplate` instead of a `url` for every survey:

```yaml
urlTemplate: "https://www.soscisurvey.de/yourproject/?q={survey}&r={participant}&prompt={prompt}"

surveys:
  start:
    - name: "start"            # ...?q=start&r=04711&prompt=83920174
      message: "Welcome!"
  daily:
    - name: "daily"            # ...?q=daily&r=04711&prompt=20481733
      # ...
```

| Placeholder | Is replaced by |
|-------------|----------------|
| `{participant}` | the participant number, the same in all links of a person |
| `{prompt}` | the [prompt ID](#prompt-ids-in-survey-links), different in every single link |
| `{survey}` | the `name` of the survey. In SoSci Survey, give the questionnaire the same name |
| `{condition}` | the code of the condition, e.g. `X4`, see [Conditions](#conditions) |
| `{within}` | the code of w, e.g. `K7`, see [Randomisation Within the Person](#randomisation-within-the-person); empty for surveys without randomisation |
| `{probability}` | the probability of w = 1, e.g. `0.6`; empty like `{within}` |

- A survey with its own `url` uses that one. The placeholders work there as well.
- If several surveys use the template, it must contain `{survey}`. Otherwise all of them would have the same link; the bot explains this and does not start.
- The inserted values are encoded for URLs. Everything else is sent exactly as written.


### Participant Numbers in Survey Links

Survey tools usually need to know which participant fills out a survey, for example through a number in the link. Instead of listing one full link per participant, you write each link only once and put the placeholder `{participant}` where the participant number belongs. The bot inserts each participant's own number there.

The placeholder alone switches the participant numbers on; no other setting is needed. It can stand anywhere in the URL, in the middle or at the end:

```yaml
      url: "https://www.surveysite.com/start?id={participant}&lang=en"   # in the middle
      url: "https://www.surveysite.com/daily/{participant}"               # at the end
```

A participant could, for example, receive these links:
- `https://www.surveysite.com/start?id=04711&lang=en`
- `https://www.surveysite.com/daily/04711`

How the participant numbers work:
- Every participant gets a **random number** when they subscribe, also if no URL contains `{participant}`, because the [[files for the data analysis|Data-Analysis]] need it. No two participants get the same number. (In `v3.0.0`: with their first survey link, and only if the URLs contain `{participant}`.)
- Numbers have `5` digits, including leading zeros, for example `04711`. To change this, write for example `participantNumberDigits: 4` outside of `surveys` (allowed: `1` to `18`).
- There is **no limit on the number of participants**. When all numbers of the configured length are taken, the next participants automatically get one digit more (for example `123456`).
- The number is **stored permanently** and used for **all** links of that participant: every start, daily and end survey, the `/survey` command, and the links sent again after a reminder. It stays the same when the participant unsubscribes and subscribes again, when the bot is restarted, and even if `participantNumberDigits` is changed later.
- Participants who subscribed with an older version of the bot get their number when the new version starts.

> **NOTE:** As soon as one URL contains `{participant}`, **every** URL must contain it. If the placeholder is missing or misspelled in a URL, for example `{particpant}`, the bot does not start and names the URL.  
> **NOTE:** Without placeholders, all URLs are sent exactly as written.  
> **NOTE:** Always put URLs in quotes, as in the examples.  
> **NOTE:** Participant numbers are available from release `v3.0.0`. Its `config.yml` template has participant numbers switched on.

The participant numbers are shown in the operator console while the bot is running (see [[Run|Run#operator-console]]).


### Consecutive Numbers

> **NOTE:** Available in versions after `v3.0.0`.

By default, participant numbers are random. For consecutive numbers in the order of subscription:

```yaml
participantNumberStart: 1       # the first number
participantNumberDigits: 3      # optional: leading zeros, 001, 002, ...
participantNumberPrefix: "P"    # optional: P001, P002, ...
```

The prefix may contain letters, digits, `-` and `_` (at most 10 characters) and also works with random numbers.

> **NOTE:** Random numbers protect your data better. Consecutive numbers show in which order people subscribed, and whoever changes the number in their link opens the survey as another participant.


### Participant Limit

> **NOTE:** Available in versions after `v3.0.0`.

```yaml
maxParticipants: 60
```

After 60 participants, everyone else gets the text `subscribe_max_participants`. People who unsubscribed count too: nobody takes their place, but they can subscribe again.


### Prompt IDs in Survey Links

> **NOTE:** Available in versions after `v3.0.0`.

With `{participant}`, your survey tool knows *who* fills out a survey. With `{prompt}`, it also knows *which link* was used:

```yaml
      url: "https://www.surveysite.com/daily?id={participant}&prompt={prompt}"
```

`{prompt}` is replaced by a random number of 8 digits that is different in every single link. If your survey tool stores it, every answer can be connected with exactly one row of the [[delivery protocol|Data-Analysis]], even if someone fills out a survey late or twice.

- Every planned date, every start survey and every link requested with `/survey` has its own prompt ID.
- A link that is sent again, after a network problem or after "No" to a reminder, keeps its ID.
- The placeholder is optional in every URL. If only some of your daily and end surveys contain it, the bot writes a warning in the log.


### Conditions

> **NOTE:** Available in versions after `v3.0.0`. `v3.0.0` only knows the lists of URLs and no block `conditions`.

A study without experimental conditions needs no setting. With conditions, the bot assigns every participant at the end of the first subscription:

```yaml
conditions:
  count: 2
  blockSize: 4         # optional
  codes: ["X4", "K9"]  # optional
```

**Block randomisation:** With `blockSize: 4`, every 4 participants form a block with 2 people in each condition, in a random order. The groups therefore have almost the same size at any time. The block size must be a multiple of the number of conditions. A larger block is harder to predict. Without `blockSize`, everyone is assigned independently (simple randomisation), so the groups can differ in size.

**What happens when someone unsubscribes?** They keep their condition and get it again when they come back. Their place in the block stays taken.

**Codes:** Participants can see their links. That is why `{condition}` in a URL is replaced by a code such as `X4`, not by the number of the condition. You can choose the codes:

```yaml
conditions:
  count: 2
  codes: ["X4", "K9"]      # for the conditions 1 and 2
```

Without `codes`, the bot invents them and shows them in the log at every start, together with the line for the config.

> **NOTE:** Copy this line into the config before your study begins. The bot stores invented codes in its database. With an empty database, for example after a test or on another computer, it invents new ones, and your survey tool does not know them.

If you want to see the number of the condition in the links, write it as a code: `codes: ["1", "2"]`.

**Different links per condition:** Either use `{condition}` in the URL, or give a survey a list with one URL per condition:

```yaml
      url:
        - "https://www.surveysite.com/start_a?id={participant}"    # condition 1
        - "https://www.surveysite.com/start_b?id={participant}"    # condition 2
```

A survey with a single URL uses it for every condition. All lists must have the same number of URLs, in the same order of conditions.

> **NOTE:** Conditions are numbered from 1. In configs without the block `conditions`, the number of URLs in the lists is the number of conditions. These configs work as before: the conditions are numbered from 0, and everyone gets a random condition at every subscription.  
> **NOTE:** Do not change `count` during a running study. You can add the block `conditions` to a running study; participants who already subscribed keep their condition.  
> **NOTE:** The operator console and the log show the condition. If the person running the bot must not know it, note this in your study protocol.  
> **NOTE:** Up to `v3.0.0`, participants could enter their condition themselves (`participantsEnterCondition`), or every condition was given to one person only (`uniqueConditions`). These settings no longer exist. Delete the lines and use the block `conditions`; `maxParticipants` limits the number of participants. If your study needs one of the old settings, keep using `v3.0.0`.


### Randomisation Within the Person

> **NOTE:** Available in versions after `v3.0.0`.

In a micro-randomised trial (MRT), it is decided at random at many points in time what a participant gets. Add `randomisation` to a daily survey, and each of its dates becomes such a decision point:

```yaml
urlTemplate: "https://www.surveysite.com/{survey}?id={participant}&prompt={prompt}"

surveys:
  daily:
    - name: "activity"
      message: "Time for a short exercise."
      schedule:
        surveyDays: "1-14"
        delayMinutesAfterWakeup: [60, 240, 420]
        randomTimeShiftMinutes: 20
      randomisation:
        mode: "choose"
        probability: 0.5
        alternative: "control"
  alternative:
    - name: "control"
      message: "Time for a short survey."
```

Right before sending, the bot draws **w**: 1 with the given probability, otherwise 0.

**1. Choose the mode.** It depends on what your intervention is, so there is no default:

| `mode` | w = 1 | w = 0 | Example |
|--------|-------|-------|---------|
| `"choose"` | this survey | the survey named in `alternative` | an exercise or a control task |
| `"send_or_skip"` | this survey | nothing is sent | a message that is the intervention itself |
| `"parameter_only"` | this survey | this survey | one questionnaire that shows different pages, depending on `{within}` in the link |

**2. Set the probability** of w = 1:

```yaml
        probability: 0.5                  # for everybody
        probability: {1: 0.3, 2: 0.6}     # for each condition; every condition needs a value
```

**3. Only for `"choose"`: add the alternative survey** to `surveys.alternative`. It has only a `name`, a `message` and, without a `urlTemplate`, a `url`. Schedule, reminder and link deletion are those of the daily survey.

**w in the links:** `{within}` is replaced by a code, so participants cannot recognise the result. Choose the codes with `withinCodes: ["v1", "v2"]` (for w = 0 and w = 1), or copy those that the bot invents from the log into the config. `{probability}` is not hidden: if your conditions differ in their probability, it tells participants their condition. You usually do not need it in the links, because `prompts.csv` contains it.

**Good to know:**

- Every draw is independent. Three times the same result in a row is normal.
- The draw is stored before the link is sent. Network problems, restarts and "No" to a reminder never change it.
- If the bot was not running at a date, there was no draw. The row in `prompts.csv` has the status `missed` and an empty `within`.
- A randomised survey cannot have `surveyCommand: true`.
- The log shows the results. If the person running the bot must not know them, note this in your study protocol.
- `randomisationSeed: 1` leads to the same draws every time. Use it only for tests.


## Texts

The texts that are sent together with a survey link are set at each survey (`message`), and the reminder questions at each survey's `reminder`. For all other texts, the bot has default texts in English and German. `language` chooses between them:

```yaml
# rest of the file...
language: "de"
# rest of the file...
```

Allowed are `"en"` (default) and `"de"`. The setting applies to all texts you do not write yourself: `texts`, the help text and reminders without a `message`. It is also the language of the [[operator console|Run#operator-console]] and of the file `overview.txt`.

To change single texts, write only these in the `texts` section:

```yaml
# rest of the file...
texts:
  welcome: "Welcome to our sleep study! Send /subscribe to take part."
  subscribe_max_participants: "Sorry, no places are left."
# rest of the file...
```

| Text | When it is sent | Default (`"en"`) | Default (`"de"`) |
|------|-----------------|------------------|------------------|
| `welcome` | answer to `/start` | Welcome to the survey bot. | Willkommen beim Umfrage-Bot. |
| `subscribe_early` | `/subscribe` before the subscription period | Sorry, the survey has not started yet. | Die Anmeldung ist noch nicht geöffnet. |
| `subscribe_late` | `/subscribe` after the subscription period | Sorry, the survey has already started. | Die Anmeldung ist bereits geschlossen. |
| `subscribe_already` | `/subscribe` when already subscribed | Sorry, you are already subscribed. | Du bist bereits angemeldet. |
| `subscribe_max_participants` | `/subscribe` when all places are taken (`maxParticipants` ¹) | Sorry, the maximum number of participants has been reached. | Leider sind keine Plätze mehr frei. |
| `subscribe_wakeup_time` | question for the wake-up time | Please tell me your wakeup time in the format | Bitte gib deine Aufwachzeit ein, im Format |
| `subscribe_working_days` ¹ | question for the working days (`weekdays: "workingDays"`) | On which days do you usually work? Tap all of these days, then tap Done. | An welchen Tagen arbeitest du normalerweise? Tippe alle diese Tage an und dann auf Fertig. |
| `weekday_names` ¹ | buttons of this question, always from Monday to Sunday | Mon, Tue, Wed, Thu, Fri, Sat, Sun | Mo, Di, Mi, Do, Fr, Sa, So |
| `working_days_done` ¹ | last button of this question | Done | Fertig |
| `working_days_missing` ¹ | "Done" without a day | Please choose at least one day. | Bitte wähle mindestens einen Tag aus. |
| `subscribe_work_start` ¹ | question for the start of work (`delayMinutesAfterWorkStart`) | At what time do you usually start work? Please answer in the format | Um wie viel Uhr beginnst du normalerweise mit der Arbeit? Bitte antworte im Format |
| `subscribe_timezone` | question for the date and time (`useTimeZoneCalculation`) | Please tell me your current date and time in the format | Bitte gib dein aktuelles Datum und deine aktuelle Uhrzeit ein, im Format |
| `unsubscribe` | answer to `/unsubscribe` | You will no longer get reminders for surveys. | Du bist abgemeldet und bekommst keine Umfragen mehr. |
| `survey_reply` | sent with the link of `/survey` | Here is your survey link. | Hier ist dein Umfrage-Link. |
| `survey_not_subscribed` | `/survey` before subscribing | You are not subscribed yet. Please send /subscribe first. | Du bist noch nicht angemeldet. Bitte sende zuerst /subscribe. |
| `unknown_message` | answer to every message the bot does not understand | Sorry, I cannot do anything with this message. I am only here to send out the questionnaires. If you have any questions, please contact the authors of the study. | Mit dieser Nachricht kann ich leider nichts anfangen. Ich bin nur dazu da, die Fragebögen zu verschicken. Bei Fragen wende dich bitte an die Verantwortlichen der Studie. |
| `reminderYes` | button of every reminder | Yes | Ja |
| `reminderNo` | button of every reminder | No | Nein |
| `problem_button` ¹ | button below `/help` and `unknown_message` ([Problem Reports](#problem-reports)) | Report a technical problem | Technisches Problem melden |
| `problem_ask` ¹ | after this button | What does not work? Please describe the problem in one message. The study team receives it with your participant number, but without your name. | Was funktioniert nicht? Bitte beschreibe das Problem in einer Nachricht. Das Studienteam bekommt sie mit deiner Teilnehmernummer, aber ohne deinen Namen. |
| `problem_ask_screenshot` ¹ | added to `problem_ask` with `allowScreenshots` | You can also send a screenshot. Please make sure that it shows nothing personal. | Du kannst auch einen Screenshot schicken. Bitte achte darauf, dass darauf nichts Persönliches zu sehen ist. |
| `problem_cancel` ¹ | button to stop the report | Cancel | Abbrechen |
| `problem_text_only` ¹ | answer to e.g. a sticker instead of a description | Please describe the problem in words. I cannot pass on this kind of message. | Bitte beschreibe das Problem in Worten. Diese Art von Nachricht kann ich nicht weitergeben. |
| `problem_thanks` ¹ | after the report | Thank you. Your report has been saved for the study team. | Danke. Deine Meldung wurde für das Studienteam gespeichert. |
| `problem_limit` ¹ | after 5 reports on one day | You have already sent several reports today. Please try again tomorrow. | Du hast heute schon mehrere Meldungen geschickt. Bitte versuche es morgen wieder. |
| `problem_answer` ¹ | in front of the answer of the study team | Answer from the study team to your report: | Antwort des Studienteams auf deine Meldung: |

¹ In versions after `v3.0.0`.

> **NOTE:** The bot adds the expected format to the questions `subscribe_wakeup_time`, `subscribe_work_start` and `subscribe_timezone`, for example `(HH:MM)`.  
> **NOTE:** Always put texts in quotes. Without quotes, YAML reads `Yes` and `No` as `true` and `false`.


### Messages the Bot Does Not Understand

Participants sometimes write to the bot, for example when they have a question. The bot answers every such message with the text `unknown_message`. This includes photos, stickers, voice messages and unknown commands. It is a good idea to write in this text how participants can reach you:

```yaml
# rest of the file...
texts:
  unknown_message: "Sorry, I cannot answer messages. If you have questions about the study, please write to study@example.com."
# rest of the file...
```

If the bot should not answer at all, use an empty text: `unknown_message: ""`.

> **NOTE:** The bot does not forward or store these messages. The log only says that a message arrived and from which Telegram ID. If participants should be able to reach you through the bot, use [Problem Reports](#problem-reports).  
> **NOTE:** While the bot is asking for the wake-up time, the working days, the start of work or the time zone, it repeats its question instead. In groups, it does not answer.  
> **NOTE:** This answer is available from release `v3.0.0`. Before, the bot did not react to such messages.


## Help Command

Participants can send `/help` to see the available commands. This works without any setting. The `help` section changes the text or switches the command off:

```yaml
# rest of the file...
help:
  help_text: "Send /subscribe to take part and /unsubscribe to leave the study.\nQuestions? study@example.com"
# rest of the file...
```

| Field | Description | Default |
|-------|-------------|---------|
| `helpEnabled` | `false`: the bot does not answer `/help` | `true` |
| `help_text` | The help text; `\n` begins a new line | a list of the commands `/subscribe` and `/unsubscribe` |
| `surveyCommandHelp` | Added to the help text when a daily survey has `surveyCommand: true` | a line about `/survey` |


## Problem Reports

> **NOTE:** Available in versions after `v3.0.0`.

Participants can report technical problems, for example a link that does not work. Reports go to a Telegram group of your study team, without the name of the person.

**Set it up:**

1. Write this line into the config and start the bot:
   ```yaml
   problemReports: true
   ```
2. Create a Telegram group for your study team and add the bot to it. The log of the bot shows the ID of the group, a negative number.
3. Stop the bot, replace the line with this block, and start the bot again:
   ```yaml
   problemReports:
     groupId: -1001234567890
   ```

**What participants see:** The answers to `/help` and to unknown messages have the button "Report a technical problem". The command `/problem` in the menu does the same. The bot asks for a description and confirms it. The question has the button "Cancel", which disappears when it is no longer needed. Everybody can send up to 5 reports per day.

**What the group sees:** the number of the report, participant number, condition, time, the last survey links and the description. To answer, reply to the message with the report (press and hold it, then *Reply*). The bot passes on the text and confirms this. Other messages in the group are not passed on.

**Commands** such as `/subscribe` do not work in groups. The bot answers that people should write to it in a private chat.

**Screenshots** are not possible by default, because they can show personal data, e.g. names of other chats. To allow them:

```yaml
problemReports:
  groupId: -1001234567890
  allowScreenshots: true
```

> **NOTE:** Participants may write personal data into a description. Only add people to the group who may see it, and mention the reports in your privacy information.  
> **NOTE:** In `v3.0.0`, `/subscribe` also works in groups: the whole group then counts as one participant and gets the survey links. Send `/unsubscribe` in the group to undo this.  
> **NOTE:** The group sees the condition of the person. Keep this in mind if the study team must be blinded.  
> **NOTE:** Without a group (`problemReports: true`), reports are only stored. The log says when one arrives. Read them with `python bot.py --export <folder>`, also while the bot is running.


## Config Files of Older Versions

Up to release `v2.0.0`, the surveys were configured with settings for all start, daily or end surveys together. These settings no longer exist. If the config file still contains one of them, the bot does not start and lists them, for example *"The config file config/config.yml still uses the old format. These settings no longer exist: urls, daily_times, endSurveyReminderEnabled."*

Where the old settings are now:

| Old setting | New place |
|-------------|-----------|
| `urls` (`start_url`, `daily_url`, `end_url`) | `url` of each survey |
| `end_url_distribution` | several end surveys |
| `daily_dates`, `end_dates`, `useDayCalculation`, `dayCalculationSettings` | `schedule` of each survey: `dates` or `surveyDays` |
| `daily_times`, `end_times`, `useTimeCalculation`, `timeCalculationSettings` | `schedule` of each survey: `times` or `delayMinutesAfterWakeup` |
| `randomTimeShiftSettings` | `schedule.randomTimeShiftMinutes` of each survey |
| `start_...`, `daily_...`, `end_...` in `linkDeletionSettings` | `linkDeletion` of each survey |
| `endSurveyReminderEnabled`, `endSurveyReminderDelayHours`, `texts.endSurveyReminder` | `reminder` of each survey |
| `texts.endSurveyReminderYes`, `texts.endSurveyReminderNo` | `texts.reminderYes`, `texts.reminderNo` |
| `texts.subscribe`, `texts.daily_reminder`, `texts.end_reminder` | `message` of each survey |
| `surveyCommandEnabled` | `surveyCommand: true` at one daily survey |

The `config.yml` that comes with the bot shows the new format in its shortest form. The database of an older version is converted automatically when the bot starts. Survey dates and reminders that an older version planned belong to no survey of the new config and are no longer sent; the bot names them in the log. Therefore, update the bot between two studies, not while participants are still receiving surveys.

> **NOTE:** If you continue with the database of an older version, press `u` and then `y` once after the first start (see [[Run|Run#start-a-new-survey-from-the-operator-console]]). This saves the old study and empties the database. Otherwise, participants of the old study still count as subscribed and cannot subscribe again. With a new, empty folder for the new version, this is not necessary.


### Settings That Are No Longer Needed

Some settings of earlier versions with the `surveys` section can be written more briefly now. The bot still reads them as before, so you do not have to change a config file that contains them:

| Former setting | Now |
|----------------|-----|
| `useParticipantNumbers: true` | `{participant}` in the URLs is enough. With `useParticipantNumbers: false`, no URL may contain the placeholder. |
| `surveysPerDay: 3` and `delayMinutesBetweenSurveys: 120` | one list: `delayMinutesAfterWakeup: [30, 150, 270]` instead of `delayMinutesAfterWakeup: 30`. The former settings cannot be combined with a list. |
| the block `linkDeletionSettings` | `deleteSubscriptionSetupMessages` and `deleteOldLinksBeforeNewLink` without the block |
| `deleteTimer` | `deleteDelayMinutes` alone switches the deletion on. With `deleteTimer: false`, the delay is not used. |
| `useDayCalculation` | `surveyDays` or `dates` alone decides. If the switch is there, `true` stands for `surveyDays` and `false` for `dates`. |
| `useTimeCalculation` | `delayMinutesAfterWakeup` or `times` alone decides. If the switch is there, `true` stands for `delayMinutesAfterWakeup` and `false` for `times`. |


## Next Step

[Run the Telegram Survey Bot Tool](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Run)
