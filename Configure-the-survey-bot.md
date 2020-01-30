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


## Link deletion


## Randomize survey times


## End survey reminder


## Survey urls


## Texts
