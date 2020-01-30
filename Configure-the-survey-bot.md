## The config file
To configure the survey bot the ```config.json```, which is located in the config folder, must be edited. Therefore you can use a text editor of your choice, for example [notepad++](https://notepad-plus-plus.org/) or the built in Editor on Windows, TextEdit on MacOS or gEdit on Linux. If you are using a linux server distribution you can open the config file in the nano text editor. Navigate to the config folder and open the json file with the command:  
```nano config.json```  

## General fields
```jsonc
{
    "api_token": "<your bot api token>",
    "surveyCommandEnabled": true,
    "participantsEnterCondition": false,
    // rest of the file...
}
```
The are three general fields. At the ```api_token``` fields you must insert the bot api token, which you will get from the BotFather. The script use this token to comunicate to your bots account.  

With the ```surveyCommandenabled``` field you can enable the survey command. If enabled every participant can request a daily survey link by entering the ```/survey``` command to the bot chat. 

The last field ```participantsEnterCondition``` defines if the participants enter their condition or if the bot chooses the condition randomly for them.

## Set survey dates and times
```jsonc
{
    // rest of the file...
    "subscription_start_date": "2020-01-27 00:00",
    "subscription_deadline": "2020-01-30 00:00",
    // rest of the file...
}
```

```jsonc
{
    // rest of the file...
    "daily_dates": ["2020-01-23", "2020-01-24", "2020-01-25"],
    "daily_times": [
        ["12:18", "12:20", "10:52", "10:42", "16:45"],
        ["10:00", "12:00"],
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



## Link deletion
```jsonc
{
    // rest of the file...
    "linkDeletionSettings": {
        "start_DeleteLinkAtSubscriptionDeadline": true,
        "start_DeleteLinkTimer": false,
        "start_DeleteDelayMinutes": 240,
        "daily_DeleteLinkAtNewLink": true,
        "daily_DeleteLinkTimer": true,
        "daily_DeleteDelayMinutes": 1,
        "end_DeleteLinkAtNewLink": false,
        "end_DeleteLinkTimer": true,
        "end_DeleteDelayMinutes": 30
    },
    // rest of the file...
}
```


## Randomize survey times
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


## End survey reminder
```jsonc
{
    // rest of the file...
    "endSurveyReminderEnabled": true,
    "endSurveyReminderDelayHours": 1,
    // rest of the file...
}
```


## Survey urls
```jsonc
{
    // rest of the file...
    "urls": {
        "start_url": [
            "https://www.yoursurveysite.de/start_cond1/",
            "https://www.yoursurveysite.de/start_cond2/"
        ],
        "daily_url": [
            "https://www.yoursurveysite.de/daily_cond1/",
            "https://www.yoursurveysite.de/daily_cond2/"
        ],
        "end_url": [
            ["https://www.yoursurveysite.de/end_cond1_link1/", "https://www.yoursurveysite.de/end_cond1_link2/"],
            ["https://www.yoursurveysite.de/end_cond2_link1/", "https://www.yoursurveysite.de/end_cond2_link2/"]
        ],
        "end_url_distribution": "RANDOM"
    },
    // rest of the file...
}
```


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
        "subscribe_wakeup_time": "Please tell me your wakeup time in the format",
        "subscribe_condition": "Please enter your condition number",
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
