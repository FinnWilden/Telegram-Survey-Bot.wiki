## Goal of the Following Steps

Configure the Telegram Survey Bot Tool settings, study parameters, and Telegram connection settings for your study.


# Configure the Telegram Survey Bot Tool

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

> **NOTE:** This page describes the config format with the `surveys` section, which is available in the source code version and from the next release after `v2.0.0`. Config files of older versions are no longer read; see [[Config Files of Older Versions|Configure#config-files-of-older-versions]].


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
| `participantsEnterCondition` | `false`: the bot assigns the condition | [General Fields](#general-fields) |
| `uniqueConditions` | `false`: any number of participants per condition | [General Fields](#general-fields) |
| `useTimeZoneCalculation` | `false`: all times are on the computer's clock | [General Fields](#general-fields) |
| `participantNumberDigits` | `5` | [Participant Numbers](#participant-numbers-in-survey-links) |
| `maxSendDelayMinutes` | `15` | [Late Survey Links](#late-survey-links) |
| `deleteOldLinksBeforeNewLink` | `false`: older links stay when a new one comes | [Only Show the Newest Link](#only-show-the-newest-link) |
| `deleteSubscriptionSetupMessages` | `false`: the questions of the subscription stay in the chat | [Link Deletion](#link-deletion) |
| `linkDeletion` of a survey | the link stays in the chat | [Link Deletion](#link-deletion) |
| `reminder` of a survey | no reminder | [Reminders](#reminders) |
| `surveyCommand` of a survey | `false`; without any survey that has it, `/survey` is off | [Survey Command](#survey-command) |
| `randomTimeShiftMinutes` of a schedule | `0`: exactly on time | [Randomize Survey Times](#randomize-survey-times) |

> **NOTE:** The bot does not start if the config contains a setting it does not know, for example because of a typo. It names the setting and suggests the right name: *"The config file config/config.yml contains an unknown setting: 'useTimezoneCalculation' (did you mean 'useTimeZoneCalculation'?)."* A typo therefore never leads to the default value without you noticing.  
> **NOTE:** To use a default value, remove the whole line. A setting without a value, such as `uniqueConditions:`, is reported as an error.  
> **NOTE:** Config files that contain all settings still work without changes, also with settings that are [no longer needed](#settings-that-are-no-longer-needed). Leaving out settings is possible in the source code version and from the next release after `v2.0.0`; before, most of them were required.


## General Fields

```yaml
api_token: "<your bot api token>"
# optional, only if you need them:
participantsEnterCondition: true
useTimeZoneCalculation: true
# rest of the file...
```

In the `api_token` field, you must insert the bot API token as a `String`. You receive this token from the BotFather. The script uses this token to communicate with your Telegram bot account.

The `participantsEnterCondition` field defines whether participants enter their condition themselves or whether the bot assigns the condition randomly. If set to `true`, the bot will ask participants for their condition during the subscription process. With `uniqueConditions: true`, the bot gives every condition to one participant only; when all conditions are taken, further participants receive the text `subscribe_max_participants`. `uniqueConditions` cannot be combined with `participantsEnterCondition: true`. Both need at least one survey with a URL for every condition, see [Conditions](#conditions). With only one URL per survey there is only one condition; the bot then does not start and explains why.

With `useTimeZoneCalculation: true`, the bot asks participants for their current date and time during the subscription (text `subscribe_timezone`) and sends all surveys at the times on the participant's own clock: a survey for `09:00` comes at 09:00 on every participant's clock, wherever they are. Wake-up times, fixed `dates` and the days after the subscription (`surveyDays`) also count on the participant's clock. Without this setting, all times are on the clock of the computer running the bot. The subscription period (`subscription_start_date`, `subscription_deadline`) is always on the computer's clock.

`participantsEnterCondition`, `uniqueConditions` and `useTimeZoneCalculation` are `Boolean` values. Without them, they are `false`.

> **NOTE:** If the date and time a participant enters differ from the computer's clock by 5 minutes or less, the bot treats both clocks as the same. The bot stores the time difference once, at the subscription. If the clocks of the participant and the computer switch to or from daylight saving time on different dates, the surveys come one hour off during that period.

> **NOTE:** Up to release `v2.0.0`, the time zone calculation shifted the surveys in the wrong direction: a participant one hour ahead got a survey for `09:00` at `11:00` on their clock, and a participant one hour behind got it two hours too early or, if that time had already passed, not at all. This is fixed in the source code version and in the next release.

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
- When the limit is over, the link is not sent any more, and the log says which survey and which participants were affected: *"The daily survey 'morning' planned for 2027-03-02-08:30 was not sent to 2 participant(s) ..."*
- If a participant has blocked the bot, the bot does not try again.
- If a survey has `randomTimeShiftMinutes`, the limit counts from the latest possible send time: a survey planned for `10:00` with a shift of `10` and a limit of `15` is sent until `10:25` at the latest.

Choose a limit that fits your study. For momentary assessments, a link that arrives much later no longer measures the intended moment. For a diary in the evening, `60` or more can be fine. If the limit is longer than the time between two surveys, participants can receive several links at once after an outage.

> **NOTE:** If the connection breaks at the exact moment a message is delivered, the bot may not learn that it arrived and sends it a second time. This is rare; the second link belongs to the same survey and carries the same participant number.  
> **NOTE:** This applies to daily and end surveys and to reminders. Messages the bot sends in direct reply to a participant, such as the start links after `/subscribe`, are not repeated.  
> **NOTE:** This setting is available in the source code version and from the next release after `v2.0.0`. Before, a link was lost for everyone if it was more than one second late, and was not tried again after a network problem.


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
| `url` | yes | The link to the survey. A single URL is used for every condition; a list contains one URL per condition, see [Survey URLs](#survey-urls). |
| `message` | yes | The text that is sent together with the link. |
| `schedule` | daily and end surveys | When the survey is sent, see [Schedule](#schedule-of-daily-and-end-surveys). Start surveys have no schedule. |
| `linkDeletion` | no | When the link is deleted again, see [Link Deletion](#link-deletion). Without it, the link stays in the chat. |
| `reminder` | no | A question whether the survey was filled out, see [Reminders](#reminders). Without it, there is no reminder. |
| `surveyCommand` | no | Daily surveys only: `true` makes `/survey` send this survey's link, see [Survey Command](#survey-command). |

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
> **NOTE:** Every schedule needs either `surveyDays` or `dates`, and either `times` or `delayMinutesAfterWakeup`. If both or none of them are there, the bot does not start and names the survey.  
> **NOTE:** `times` apply to every survey day of the survey. If a survey should come at different times on different days, add it twice under two names, for example `"weekdayMorning"` with `surveyDays: "1-5"` and `"weekendMorning"` with `surveyDays: "6-7"`. Both can use the same URL.  
> **NOTE:** The time zone calculation applies to every combination.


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

> **NOTE:** Up to release `v2.0.0`, surveys were only shifted to later times, by 0 to `randomTimeShiftMinutes` minutes. This is fixed in the source code version and in the next release.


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

Every survey, start, daily or end, can have its own reminder: write a `reminder` block at the survey. `delayHours` after the link was sent, the bot asks the participants with `message` whether they have already completed the survey. If a participant selects `"No"`, the link of that survey is sent again; `"Yes"` only removes the question.

[[images/endsurveyreminder.PNG]]

The button labels are the same for every reminder and are set with `reminderYes` and `reminderNo` in the `texts` section.

> **NOTE:** `delayHours` (at least `1`) is required. Without `message`, the bot asks *"Have you already filled out the survey?"*, or the same question in German with `language: "de"`.  
> **NOTE:** To switch a reminder off without deleting its settings, add `enabled: false` to the block.  
> **NOTE:** Reminders are stored in the database and are planned again after a restart.  
> **NOTE:** Participants who unsubscribe after receiving a link get no reminder for it. Up to release `v2.0.0`, a reminder that was already planned still arrived; this is fixed in the source code version and in the next release.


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

> **NOTE:** Up to release `v2.0.0`, only the questions and mistyped answers were deleted; the valid answers stayed in the chat. This is fixed in the source code version and in the next release.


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

> **NOTE:** **Telegram only allows bots to delete messages within 48 hours after sending them.** Links that are older can no longer be deleted and remain visible to the participant. This affects:
> - delays of 2880 minutes (48 hours) or more in `deleteDelayMinutes`,
> - start links sent more than 48 hours before the subscription deadline,
> - links that became due while the bot was stopped for a longer time.
>
> The bot warns about the first two cases in the log when it starts, and reports links that could not be deleted because of their age with a warning such as *"3 message(s) could not be deleted because they were sent more than 48 hours ago"*.

> **NOTE:** Up to release `v2.0.0`, timed deletions were only kept in memory and were lost when the bot was restarted, and deleting at the subscription deadline did not delete the start links. Both are fixed in the source code version and in the next release.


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
- Every participant gets a **random number** when they receive their first survey link. No two participants get the same number.
- Numbers have `5` digits, including leading zeros, for example `04711`. To change this, write for example `participantNumberDigits: 4` outside of `surveys` (allowed: `1` to `18`).
- There is **no limit on the number of participants**. When all numbers of the configured length are taken, the next participants automatically get one digit more (for example `123456`).
- The number is **stored permanently** and used for **all** links of that participant: every start, daily and end survey, the `/survey` command, and the links sent again after a reminder. It stays the same when the participant unsubscribes and subscribes again, when the bot is restarted, and even if `participantNumberDigits` is changed later.
- Participants who already subscribed before the placeholder was added get their number with their next survey link.

> **NOTE:** As soon as one URL contains `{participant}`, **every** URL must contain it. If the placeholder is missing or misspelled in a URL, for example `{particpant}`, the bot does not start and names the URL.  
> **NOTE:** If no URL contains `{participant}`, all URLs are sent exactly as written.  
> **NOTE:** Always put URLs in quotes, as in the examples.  
> **NOTE:** Participant numbers are available in the source code version and from the next release after `v2.0.0`. Its `config.yml` template has participant numbers switched on.

The participant numbers are shown in the operator console while the bot is running (see [[Run|Run#operator-console]]).


### Conditions

You can use different URLs for different experimental conditions. Write the `url` of a survey as a list with one URL per condition:

```yaml
# rest of the file...
surveys:
  start:
    - name: "start"
      url:
        - "https://www.surveysite.com/start_cond1?id={participant}"
        - "https://www.surveysite.com/start_cond2?id={participant}"
      # ...
  daily:
    - name: "daily"
      url:
        - "https://www.surveysite.com/daily_cond1?id={participant}"
        - "https://www.surveysite.com/daily_cond2?id={participant}"
      # ...
  end:
    - name: "end"
      url: "https://www.surveysite.com/end?id={participant}"   # the same for both conditions
      # ...
# rest of the file...
```

The number of URLs in the lists is the number of conditions. A survey with a single URL sends it to participants of every condition, as the end survey in the example.

Conditions can either:
- be assigned randomly by the bot
- or be entered manually by participants (see [[General fields|Configure#general-fields]])

> **NOTE:** All surveys with a URL list must have the same number of URLs, in the same order of conditions.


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
| `subscribe_max_participants` | `/subscribe` when all conditions are taken (`uniqueConditions`) | Sorry, the maximum number of participants has been reached. | Leider sind keine Plätze mehr frei. |
| `subscribe_wakeup_time` | question for the wake-up time | Please tell me your wakeup time in the format | Bitte gib deine Aufwachzeit ein, im Format |
| `subscribe_condition` | question for the condition (`participantsEnterCondition`) | Please enter your condition number | Bitte gib deine Bedingungsnummer ein |
| `subscribe_timezone` | question for the date and time (`useTimeZoneCalculation`) | Please tell me your current date and time in the format | Bitte gib dein aktuelles Datum und deine aktuelle Uhrzeit ein, im Format |
| `unsubscribe` | answer to `/unsubscribe` | You will no longer get reminders for surveys. | Du bist abgemeldet und bekommst keine Umfragen mehr. |
| `survey_reply` | sent with the link of `/survey` | Here is your survey link. | Hier ist dein Umfrage-Link. |
| `survey_not_subscribed` | `/survey` before subscribing | You are not subscribed yet. Please send /subscribe first. | Du bist noch nicht angemeldet. Bitte sende zuerst /subscribe. |
| `unknown_message` | answer to every message the bot does not understand | Sorry, I cannot do anything with this message. I am only here to send out the questionnaires. If you have any questions, please contact the authors of the study. | Mit dieser Nachricht kann ich leider nichts anfangen. Ich bin nur dazu da, die Fragebögen zu verschicken. Bei Fragen wende dich bitte an die Verantwortlichen der Studie. |
| `reminderYes` | button of every reminder | Yes | Ja |
| `reminderNo` | button of every reminder | No | Nein |

> **NOTE:** The bot adds the expected format to the three questions `subscribe_wakeup_time`, `subscribe_timezone` and `subscribe_condition`, for example `(HH:MM)`.  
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

> **NOTE:** The bot does not forward or store these messages. The log only says that a message arrived and from which Telegram ID.  
> **NOTE:** While the bot is asking for the wake-up time, the condition or the time zone, it repeats its question instead. In groups, it does not answer.  
> **NOTE:** This answer is available in the source code version and from the next release after `v2.0.0`. Before, the bot did not react to such messages.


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
