A Telegram bot account can be created and configured with the [BotFather](https://core.telegram.org/bots#6-botfather).
For that start a new conversation on your telegram app (I recommend the desktop app for this) by adding
```
@botfather
```
in the searchbar on the *Chats* page and pressing *Enter*. 
Then create a new bot by texting
```
/newbot
```
to the *BotFather*. You will be asked to give your bot a *\<name>* and a *\<username>* that must end with *_bot* and be unique. You will recive an API token, save it somewhere for later use in the setup file.
Next configure your bot with new commands by first texting your bots username to the *BotFather*
```
@<username>
```
and than 
```
/setcommands
```
to setup new commands for your bot. Text the following four commands to the *BotFather* (they can be in one message):
```
subscribe - subscribe to the survey
unsubscribe - unsubscribe from the survey
help - send me help
survey - send me a daily survey
```
> You can replace the text on the right side with a description of your choice

Next step:
- [Linux](https://github.com/Raze97/Telegram-Survey-Bot/wiki/Instruction-Linux)
- [MacOS](https://github.com/Raze97/Telegram-Survey-Bot/wiki/Instruction-MacOS)
- [Windows](https://github.com/Raze97/Telegram-Survey-Bot/wiki/Instruction-Windows)
- [Source Code](https://github.com/Raze97/Telegram-Survey-Bot/wiki/Instruction-Source-Code)