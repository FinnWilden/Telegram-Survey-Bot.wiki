## Goal of the Following Steps

Configure the Telegram Survey Bot Tool settings, study parameters, and Telegram connection settings for your study.


# Configure the Telegram Survey Bot Tool

## The Config File

To configure the survey bot, edit the `config.json` file located in the `config` folder using a text editor of your choice.

Here are some examples for different operating systems:

- **Linux:** Open a terminal and navigate to the folder containing the config directory. Then use commands such as `nano config/config.json`, `vim config/config.json`, or graphical editors such as `gedit config/config.json` or VS Code with `code config/config.json`.

- **macOS:** Use the built-in TextEdit application by right-clicking the file in Finder and selecting **Open With → TextEdit**, or use editors such as VS Code (`code config/config.json`) or Sublime Text.

- **Windows:** Use Notepad by right-clicking the file and selecting **Open With → Notepad**, or use editors such as Notepad++ (`notepad++ config\config.json`) or VS Code (`code config\config.json`).

The config file is written in [JavaScript Object Notation (JSON)](https://www.json.org/json-en.html).

The following data types are used:

| Name    | Allowed Values                                |
|---------|-----------------------------------------------|
| String  | `"your value in quotes"`                      |
| Integer | Numerical values such as `1` or `42`          |
| Boolean | `true` or `false`                             |
| List    | Elements inside `[]` such as `[1,2,3,4]`      |

> **NOTE:** You can easily extend lists by adding a new `,` followed by the new value.


## General Fields

```jsonc
{
    "api_token": "<your bot api token>",
    "surveyCommandEnabled": true,
    "participantsEnterCondition": false,
    // rest of the file...
}
```

There are three general fields.

In the `api_token` field, you must insert the bot API token as a `String`. You receive this token from the BotFather. The script uses this token to communicate with your Telegram bot account.

With the `surveyCommandEnabled` field, you can enable the survey command. If enabled, participants can request a daily survey link themselves by entering the `/survey` command in the bot chat.

The `participantsEnterCondition` field defines whether participants enter their condition themselves or whether the bot assigns the condition randomly. If set to `true`, the bot will ask participants for their condition during the subscription process.

The last two fields are `Boolean` values.


## Set Survey Dates and Times

```jsonc
{
    // rest of the file...
    "subscription_start_date": "2020-01-19 00:00",
    "subscription_deadline": "2020-01-22 00:00",
    // rest of the file...
}
```

The `subscription_start_date` and `subscription_deadline` fields define the registration period. During this period, participants can subscribe to the bot using the `/subscribe` command. After subscribing, participants receive the link to the start survey.

> **NOTE:** These timestamps must be entered in the format `YYYY-mm-dd HH:MM`.


```jsonc
{
    // rest of the file...
    "daily_dates": ["2020-01-23", "2020-01-24"],
    "daily_times": [
        ["10:00", "12:00", "13:15"],
        ["10:00"]
    ],
    "end_dates": ["2020-01-26", "2020-01-27"],
    "end_times": [
        ["08:00", "18:45"],
        ["10:00", "11:20"]
    ],
    // rest of the file...
}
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


```jsonc
{
    // rest of the file...
    "useDayCalculation": true,
    "dayCalculationSettings": {
        "daily_SurveyDays": [1, 2, 5],
        "end_SurveyDays": [6, 9]
    },
    // rest of the file...
}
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


```jsonc
{
    // rest of the file...
    "useTimeCalculation": true,
    "timeCalculationSettings": {
        "daily_DelayMinutesAfterWakeup": 30,
        "daily_SurveysPerDay": 3,
        "daily_DelayMinutesBetweenSurveys": 120,
        "end_DelayMinutesAfterWakeup": 60,
        "end_SurveysPerDay": 2,
        "end_DelayMinutesBetweenSurveys": 120
    },
    // rest of the file...
}
```

The time calculation feature can be used to calculate survey times individually based on the participant's wake-up time.

If `useTimeCalculation` is set to `true`, the fields `daily_times` and `end_times` will be ignored. During subscription, the bot will ask each participant for their wake-up time.

Given the example above and a participant entering `08:00` as the wake-up time:
- daily surveys will be sent at `08:30`, `10:30`, and `12:30`
- end surveys will be sent at `09:00` and `11:00`

> **NOTE:** If `end_SurveysPerDay` is set to `1`, the value in `end_DelayMinutesBetweenSurveys` will be ignored.

> **NOTE:** Day and time calculation can be combined. You can calculate survey times based on wake-up times and survey days based on subscription dates simultaneously.


## Link Deletion

```jsonc
{
    // rest of the file...
    "linkDeletionSettings": {
        "start_DeleteLinkAtSubscriptionDeadline": true,
        "start_DeleteLinkTimer": false,
        "start_DeleteDelayMinutes": 240,
        "daily_DeleteLinkAtNewLink": true,
        "daily_DeleteLinkTimer": false,
        "daily_DeleteDelayMinutes": 10,
        "end_DeleteLinkAtNewLink": false,
        "end_DeleteLinkTimer": true,
        "end_DeleteDelayMinutes": 30
    },
    // rest of the file...
}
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

> **NOTE:** If both `..._DeleteLinkTimer` and `..._DeleteLinkAtNewLink` are set to `true`, the first event that occurs will trigger the deletion.


## Randomize Survey Times

```jsonc
{
    // rest of the file...
    "randomTimeShiftSettings": {
        "daily_RandomTimeShiftMinutes": 0,
        "end_RandomTimeShiftMinutes": 0
    },
    // rest of the file...
}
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

```jsonc
{
    // rest of the file...
    "endSurveyReminderEnabled": true,
    "endSurveyReminderDelayHours": 1,
    // rest of the file...
}
```

The end survey reminder feature allows you to remind participants to complete the end survey.

The reminder delay is specified using `endSurveyReminderDelayHours`.

Once the specified delay has passed after the scheduled end survey time, the bot asks participants whether they have already completed the survey. If the participant selects `"No"`, a new survey link will be sent.

[[images/endsurveyreminder.PNG]]


## Survey URLs

```jsonc
{
    // rest of the file...
    "urls": {
        "start_url": [
            "https://www.surveysite.com/start_cond1/",
            "https://www.surveysite.com/start_cond2/"
        ],
        "daily_url": [
            "https://www.surveysite.com/daily_cond1/",
            "https://www.surveysite.com/daily_cond2/"
        ],
        "end_url": [
            ["https://www.surveysite.com/end_cond1_link1/", "https://www.surveysite.com/end_cond1_link2/"],
            ["https://www.surveysite.com/end_cond2_link1/", "https://www.surveysite.com/end_cond2_link2/"]
        ],
        "end_url_distribution": "RANDOM"
    },
    // rest of the file...
}
```

In the `urls` section, you can define the survey URLs.

You can use multiple URLs for different experimental conditions for:
- start surveys
- daily surveys
- end surveys

Conditions can either:
- be assigned randomly by the bot
- or be entered manually by participants (see [[General fields| Configure#General fields]])

You can also define multiple end survey links per condition.

The following distribution strategies are available:

- **NONE:**  
  Only the first link in each list is used.

- **DAY:**  
  A different link is used for each end survey day.

- **TIME:**  
  A different link is used for each end survey time.

- **MIXED:**  
  A unique link is used for every combination of day and time.

- **RANDOM:**  
  Links are selected randomly.

The strategy is configured using the `end_url_distribution` field.

> **NOTE:** Each URL field (`start`, `daily`, and `end`) must contain the same number of conditions.


## Texts

```jsonc
{
    // rest of the file...
    "texts": {
        "welcome": "Welcome to the survey bot.",
        "subscribe": "You will get now reminders for the actual survey. Please fill out the start survey.",
        "subscribe_early": "Sorry, the survey has not started yet.",
        "subscribe_late": "Sorry, the survey has already started.",
        "subscribe_already": "Sorry, you are already subscribed.",
        "subscribe_wakeup_time": "Please tell me your wakeup time.",
        "subscribe_condition": "Please enter your condition number.",
        "unsubscribe": "You will get no longer reminder for actual surveys.",
        "daily_reminder": "Hi there, it is time for a daily survey.",
        "end_reminder": "Hi, it is time for the end survey.",
        "survey_reply": "Here is your survey link.",
        "endSurveyReminder": "Hi, have you already participated the end survey?",
        "endSurveyReminderYes": "Yes",
        "endSurveyReminderNo": "No"
    },
    "help": {
        "helpEnabled": true,
        "help_text": "Here are all available commands:\n/subscribe - activates the reminder service\n/unsubscribe - deactivates the reminder service",
        "surveyCommandHelp": "\n/survey - send you an daily survey link"
    }
}
```

You can customize all text messages sent by the survey bot to participants.

You can also enable or disable the help command for participants.


## Next Step

[Run the Telegram Survey Bot Tool](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Run)