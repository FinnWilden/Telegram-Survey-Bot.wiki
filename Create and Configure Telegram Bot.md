### Goal of the following steps
Create and configure a Telegram bot using BotFather and obtain the API token required to connect the bot to the software.

## Steps
### Create Telegram Bot
A Telegram bot account can be created and configured with the [BotFather](https://core.telegram.org/bots#6-botfather).
For that start a new conversation on your telegram app (I recommend the desktop app for this) by adding
```Telegram
@botfather
```
in the searchbar on the *Chats* page and pressing *Enter*. 
Then create a new bot by texting
```Telegram
/newbot
```
to the *BotFather*. You will be asked to give your bot a *\<name>* and a *\<username>* that must end with *_bot* and be unique. You will recive an API token (a secret password that allows your bot to connect to Telegram), save it somewhere for later use in the setup file.

### Configure Telegram Bot
Next configure your bot with new commands by first texting your bots username to the *BotFather*
```Telegram
@<username>
```
and than 
```Telegram
/setcommands
```
to setup new commands for your bot. Text the following four commands to the *BotFather* (they can be in one message):
```Telegram
subscribe - subscribe to the survey
unsubscribe - unsubscribe from the survey
help - send me help
survey - send me a daily survey
```
> You can replace the text on the right side with a description of your choice

## Next step: [Install the Telegram Survey Bot Tool](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Download-Precompiled)

### Commen Issues