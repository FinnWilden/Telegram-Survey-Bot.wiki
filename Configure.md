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


## General Fields

```yaml
api_token: "<your bot api token>"
surveyCommandEnabled: true
participantsEnterCondition: false
# rest of the file...
```

There are three general fields.

In the `api_token` field, you must insert the bot API token as a `String`. You receive this token from the BotFather. The script uses this token to communicate with your Telegram bot account.

With the `surveyCommandEnabled` field, you can enable the survey command. If enabled, participants can request a daily survey link themselves by entering the `/survey` command in the bot chat.

The `participantsEnterCondition` field defines whether participants enter their condition themselves or whether the bot assigns the condition randomly. If set to `true`, the bot will ask participants for their condition during the subscription process.

The last two fields are `Boolean` values.


## Set Survey Dates and Times

```yaml
# rest of the file...
subscription_start_date: "2020-01-19 00:00"
subscription_deadline: "2020-01-22 00:00"
# rest of the file...
```

The `subscription_start_date` and `subscription_deadline` fields define the registration period. During this period, participants can subscribe to the bot using the `/subscribe` command. After subscribing, participants receive the link to the start survey.

> **NOTE:** These timestamps must be entered in the format `YYYY-mm-dd HH:MM`.


```yaml
# rest of the file...
daily_dates:
  - "2020-01-23"
  - "2020-01-24"
daily_times:
  - ["10:00", "12:00", "13:15"]
  - ["10:00"]
end_dates:
  - "2020-01-26"
  - "2020-01-27"
end_times:
  - ["08:00", "18:45"]
  - ["10:00", "11:20"]
# rest of the file...
```

Using `daily_dates`, `daily_times`, `end_dates`, and `end_times`, fixed dates and times for daily and end surveys can be defined for all participants.

For every date in a date list, one corresponding list of times must be provided.

In the example above, daily surveys will be sent on `2020-01-23` at:
- `10:00`
- `12:00`
- `13:15`

and on `2020-01-24` at:
- `10:00`

> **NOTE:** Dates must be entered in the format `YYYY-mm-dd`.  
> **NOTE:** Times must be entered in the format `HH:MM`.  
> **NOTE:** If you add a new date to a date list, you must also add a corresponding time list to the associated times field.


```yaml
# rest of the file...
useDayCalculation: true
dayCalculationSettings:
  daily_SurveyDays: [1, 2, 5]
  end_SurveyDays: [6, 9]
# rest of the file...
```

The day calculation feature can be used to calculate survey days individually for each participant based on the subscription date.

If `useDayCalculation` is set to `true`, the fields `daily_dates` and `end_dates` will be ignored.

When a participant subscribes, the script calculates individual survey dates based on the values in `daily_SurveyDays` and `end_SurveyDays`. The integer values represent delays in days after the subscription date.

For example, if a participant subscribes on `2020-01-01`, the participant will receive daily surveys on:
- `2020-01-02`
- `2020-01-03`
- `2020-01-06`

and end surveys on:
- `2020-01-07`
- `2020-01-10`


```yaml
# rest of the file...
useTimeCalculation: true
timeCalculationSettings:
  daily_DelayMinutesAfterWakeup: 30
  daily_SurveysPerDay: 3
  daily_DelayMinutesBetweenSurveys: 120
  end_DelayMinutesAfterWakeup: 60
  end_SurveysPerDay: 2
  end_DelayMinutesBetweenSurveys: 120
# rest of the file...
```

The time calculation feature can be used to calculate survey times individually based on the participant's wake-up time.

If `useTimeCalculation` is set to `true`, the fields `daily_times` and `end_times` will be ignored. During subscription, the bot will ask each participant for their wake-up time.

Given the example above and a participant entering `08:00` as the wake-up time:
- daily surveys will be sent at `08:30`, `10:30`, and `12:30`
- end surveys will be sent at `09:00` and `11:00`

> **NOTE:** If `end_SurveysPerDay` is set to `1`, the value in `end_DelayMinutesBetweenSurveys` will be ignored.

> **NOTE:** Day and time calculation can be combined. You can calculate survey times based on wake-up times and survey days based on subscription dates simultaneously.


### Combining Survey Days and Survey Times

The **days** and the **times** of the surveys are configured independently. `useDayCalculation` only decides which days are used, `useTimeCalculation` only decides which times are used. All four combinations are possible:

| | `useTimeCalculation: false` | `useTimeCalculation: true` |
|---|---|---|
| **`useDayCalculation: false`** | Fixed dates (`daily_dates`, `end_dates`) at fixed times (`daily_times`, `end_times`) | Fixed dates at times based on the wake-up time |
| **`useDayCalculation: true`** | Days after subscription (`daily_SurveyDays`, `end_SurveyDays`) at fixed times (`daily_times`, `end_times`) | Days after subscription at times based on the wake-up time |

**Day calculation with fixed times** is useful when every participant should start on their own day, but all surveys should be sent at the same clock times. Each list in `daily_times` belongs to the survey day at the same position in `daily_SurveyDays`:

```yaml
# rest of the file...
useDayCalculation: true
dayCalculationSettings:
  daily_SurveyDays: [1, 2, 5]
  end_SurveyDays: [7]
daily_times:
  - ["09:00", "18:00"]           # times for day 1
  - ["12:00"]                    # times for day 2
  - ["08:30", "13:00", "20:00"]  # times for day 5
end_times:
  - ["10:00"]                    # times for day 7
useTimeCalculation: false
# rest of the file...
```

A participant who subscribes on `2020-01-01` receives daily surveys on:
- `2020-01-02` at `09:00` and `18:00`
- `2020-01-03` at `12:00`
- `2020-01-06` at `08:30`, `13:00` and `20:00`

and the end survey on `2020-01-08` at `10:00`.

> **NOTE:** `daily_times` must contain exactly one time list per entry in `daily_SurveyDays`, and `end_times` one per entry in `end_SurveyDays`. Otherwise the bot does not start and reports, for example, *"Not enough time lists in 'daily_times' to match number of dates in 'dayCalculationSettings.daily_SurveyDays'."*  
> **NOTE:** The day values count from the subscription day: `0` is the day of subscription, `1` the following day.  
> **NOTE:** `daily_times` and `end_times` are only ignored when `useTimeCalculation` is `true`. `daily_dates` and `end_dates` are only ignored when `useDayCalculation` is `true`.  
> **NOTE:** Random time shifts (see [[Randomize Survey Times|Configure#randomize-survey-times]]) and the time zone calculation also apply to every combination.


## Link Deletion

```yaml
# rest of the file...
linkDeletionSettings:
  start_DeleteLinkAtSubscriptionDeadline: true
  start_DeleteLinkTimer: false
  start_DeleteDelayMinutes: 240
  daily_DeleteLinkAtNewLink: true
  daily_DeleteLinkTimer: false
  daily_DeleteDelayMinutes: 10
  end_DeleteLinkAtNewLink: false
  end_DeleteLinkTimer: true
  end_DeleteDelayMinutes: 30
  deleteOldLinksBeforeNewLink: false
# rest of the file...
```

The link deletion settings allow you to configure how long survey links remain visible in the chat.

Start survey links can either:
- be deleted at the subscription deadline
- or be deleted automatically after a specified number of minutes

This behavior is configured using:
- `start_DeleteLinkAtSubscriptionDeadline`
- `start_DeleteLinkTimer`
- `start_DeleteDelayMinutes`

Daily and end survey links can either:
- be deleted when the next link is sent
- or be deleted automatically after a specified delay

This behavior is configured using:
- `..._DeleteLinkAtNewLink`
- `..._DeleteLinkTimer`
- `..._DeleteDelayMinutes`

> **NOTE:** If both `..._DeleteLinkTimer` and `..._DeleteLinkAtNewLink` are set to `true`, the first event that occurs will trigger the deletion. The same applies to start links with both the deadline and the timer.

With `start_DeleteLinkAtSubscriptionDeadline`, the subscription questions and answers (for example the wake-up time) are deleted at the deadline as well. To delete them right after the subscription instead, set `deleteSubscriptionSetupMessages: true`. `..._DeleteLinkAtNewLink` only deletes links of the same kind: a new daily link deletes earlier daily links, a new end link earlier end links.


### Only Show the Newest Link

With the settings above, a link can still be visible when the next link arrives. For example, a start link that is deleted 4 hours after sending is still shown when the first daily link comes 1 hour later, or the last daily link of a day is still shown when the end link arrives. Sometimes this is intended; often it is not.

To make sure that participants only ever see the newest link, set:

```yaml
linkDeletionSettings:
  # ...the other settings...
  deleteOldLinksBeforeNewLink: true
```

Then, right before a new survey link is sent to a participant, the bot deletes all of their older start, daily and end links that are still shown, no matter of which kind. This also applies to links sent with `/survey` and to the end link that is sent again after answering "No" to the end survey reminder. The other settings still apply in addition: a timer can delete a link earlier, for example when there are several hours between two links.

If the setting is missing in your config file, it counts as `false`, so older config files keep working unchanged.

> **NOTE:** The bot checks your settings when it starts. If a link would still be shown when the next one arrives, it writes a warning such as *"Survey links overlap: ... start link -> daily link: the start link is deleted 20 min after sending, the next link comes after 3 min"*. It names every kind of overlap it found. If the overlap is intended, you can ignore the warning; otherwise switch on `deleteOldLinksBeforeNewLink` or shorten the delays. With `useTimeCalculation`, the bot assumes that a participant subscribes at the wake-up time they enter; without it, the subscription time is not known in advance, so the start link is not checked. Random time shifts are not included.

> **NOTE:** `deleteOldLinksBeforeNewLink` is available in the source code version and from the next release after `v2.0.0`.


### Reliable Deletion, Also After a Restart

The bot stores in its database when each link is to be deleted, and checks every 30 seconds for links that are due. A link is therefore deleted at most about 30 seconds after its time. If the bot was stopped or crashed in the meantime, it deletes all links that became due during that time right after it starts again. Planned deletions also still happen when a participant unsubscribes.

> **NOTE:** **Telegram only allows bots to delete messages within 48 hours after sending them.** Links that are older can no longer be deleted and remain visible to the participant. This affects:
> - delays of 2880 minutes (48 hours) or more in `..._DeleteDelayMinutes`,
> - start links sent more than 48 hours before the subscription deadline,
> - links that became due while the bot was stopped for a longer time.
>
> The bot warns about the first two cases in the log when it starts, and reports links that could not be deleted because of their age with a warning such as *"3 message(s) could not be deleted because they were sent more than 48 hours ago"*.

> **NOTE:** Up to release `v2.0.0`, timed deletions were only kept in memory and were lost when the bot was restarted, and deleting at the subscription deadline did not delete the start links. Both are fixed in the source code version and in the next release.


## Randomize Survey Times

```yaml
# rest of the file...
randomTimeShiftSettings:
  daily_RandomTimeShiftMinutes: 0
  end_RandomTimeShiftMinutes: 0
# rest of the file...
```

You can randomize survey times using the fields:
- `daily_RandomTimeShiftMinutes`
- `end_RandomTimeShiftMinutes`

Only positive integer values are allowed.

For example, if `daily_RandomTimeShiftMinutes` is set to `10` and the scheduled survey time is `10:00`, the survey will be sent randomly between:
- `09:50`
- and `10:10`

> **NOTE:** Time randomization works both with and without time calculation.


## End Survey Reminder

```yaml
# rest of the file...
endSurveyReminderEnabled: true
endSurveyReminderDelayHours: 1
# rest of the file...
```

The end survey reminder feature allows you to remind participants to complete the end survey.

The reminder delay is specified using `endSurveyReminderDelayHours`.

Once the specified delay has passed after the scheduled end survey time, the bot asks participants whether they have already completed the survey. If the participant selects `"No"`, a new survey link will be sent.

[[images/endsurveyreminder.PNG]]


## Survey URLs

```yaml
# rest of the file...
useParticipantNumbers: true
participantNumberDigits: 5

urls:
  start_url:
    - "https://www.surveysite.com/start?id={participant}"
  daily_url:
    - "https://www.surveysite.com/daily?id={participant}"
  end_url:
    - "https://www.surveysite.com/end?id={participant}"
  end_url_distribution: "NONE"
# rest of the file...
```

In the `urls` section, you define the links to your start, daily, and end surveys. One URL per survey type is enough for a study with a single condition.


### Participant Numbers in Survey Links

Survey tools usually need to know which participant fills out a survey, for example through a number in the link. Instead of listing one full link per participant, you write each link only once and put the placeholder `{participant}` where the participant number belongs. The bot inserts each participant's own number there.

The placeholder can stand anywhere in the URL, in the middle or at the end:

```yaml
start_url:
  - "https://www.surveysite.com/start?id={participant}&lang=en"   # in the middle
daily_url:
  - "https://www.surveysite.com/daily/{participant}"               # at the end
```

With `participantNumberDigits: 5`, a participant could, for example, receive these links:
- `https://www.surveysite.com/start?id=04711&lang=en`
- `https://www.surveysite.com/daily/04711`

How the participant numbers work:
- Every participant gets a **random number** when they receive their first survey link. No two participants get the same number.
- `participantNumberDigits` sets the length of the number, including leading zeros (default: `5`, allowed: `1` to `18`). With `5` digits, numbers look like `04711`.
- There is **no limit on the number of participants**. When all numbers of the configured length are taken, the next participants automatically get one digit more (for example `123456`).
- The number is **stored permanently** and used for **all** links of that participant: start, daily, and end survey, the `/survey` command, and the end survey reminder. It stays the same when the participant unsubscribes and subscribes again, when the bot is restarted, and even if `participantNumberDigits` is changed later.
- Participants who already subscribed before `useParticipantNumbers` was switched on get their number with their next survey link.

> **NOTE:** While `useParticipantNumbers` is `true`, **every** URL must contain `{participant}`. If a URL is missing the placeholder, the bot does not start and names the URL.  
> **NOTE:** Set `useParticipantNumbers` to `false` to send all URLs exactly as written. In that case, the URLs must not contain `{participant}`. Config files without the two fields behave like `useParticipantNumbers: false`.  
> **NOTE:** Always put URLs in quotes, as in the examples.  
> **NOTE:** Participant numbers are available in the source code version and from the next release after `v2.0.0`. Its `config.yml` template has participant numbers switched on.

The participant numbers are shown in the operator console while the bot is running (see [[Run|Run#operator-console]]).


### Conditions

You can use multiple URLs for different experimental conditions. Each additional URL in `start_url`, `daily_url`, and `end_url` adds one condition:

```yaml
# rest of the file...
urls:
  start_url:
    - "https://www.surveysite.com/start_cond1?id={participant}"
    - "https://www.surveysite.com/start_cond2?id={participant}"
  daily_url:
    - "https://www.surveysite.com/daily_cond1?id={participant}"
    - "https://www.surveysite.com/daily_cond2?id={participant}"
  end_url:
    - "https://www.surveysite.com/end_cond1?id={participant}"
    - "https://www.surveysite.com/end_cond2?id={participant}"
  end_url_distribution: "NONE"
# rest of the file...
```

Conditions can either:
- be assigned randomly by the bot
- or be entered manually by participants (see [[General fields| Configure#General fields]])

> **NOTE:** Each URL field (`start_url`, `daily_url`, and `end_url`) must contain the same number of conditions.


### Several End Survey Links per Condition

If you want to send a different end survey link on different end survey days or times, write the end URLs of a condition as a list in square brackets:

```yaml
# rest of the file...
  end_url:
    - ["https://www.surveysite.com/end_cond1_link1?id={participant}", "https://www.surveysite.com/end_cond1_link2?id={participant}"]
    - ["https://www.surveysite.com/end_cond2_link1?id={participant}", "https://www.surveysite.com/end_cond2_link2?id={participant}"]
  end_url_distribution: "DAY"
# rest of the file...
```

The `end_url_distribution` field decides which link of the list is used:

- **NONE:**  
  One end link per condition. Write it as a plain URL without brackets.

- **DAY:**  
  A different link is used for each end survey day.

- **TIME:**  
  A different link is used for each end survey time.

- **MIXED:**  
  A unique link is used for every combination of day and time.

- **RANDOM:**  
  Links are selected randomly.

> **NOTE:** With `DAY`, `TIME`, and `MIXED`, the number of links per condition must match the number of end survey days, times, or both. The bot checks this when it starts.  
> **NOTE:** With a single end link per condition, the square brackets are not needed. `- "https://..."` and `- ["https://..."]` mean the same.


## Texts

```yaml
# rest of the file...
texts:
  welcome: "Welcome to the survey bot."
  subscribe: "You will get now reminders for the actual survey. Please fill out the start survey."
  subscribe_early: "Sorry, the survey has not started yet."
  subscribe_late: "Sorry, the survey has already started."
  subscribe_already: "Sorry, you are already subscribed."
  subscribe_wakeup_time: "Please tell me your wakeup time."
  subscribe_condition: "Please enter your condition number."
  unsubscribe: "You will get no longer reminder for actual surveys."
  daily_reminder: "Hi there, it is time for a daily survey."
  end_reminder: "Hi, it is time for the end survey."
  survey_reply: "Here is your survey link."
  endSurveyReminder: "Hi, have you already participated the end survey?"
  endSurveyReminderYes: "Yes"
  endSurveyReminderNo: "No"
help:
  helpEnabled: true
  help_text: "Here are all available commands:\n/subscribe - activates the reminder service\n/unsubscribe - deactivates the reminder service"
  surveyCommandHelp: "\n/survey - send you an daily survey link"
```

You can customize all text messages sent by the survey bot to participants.

You can also enable or disable the help command for participants.


## Next Step

[Run the Telegram Survey Bot Tool](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Run)