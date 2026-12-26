## Goal of the Following Steps

Create and configure a Telegram bot using BotFather and obtain the API token required to connect the bot to the software.


## Steps

### Create a Telegram Bot

A Telegram bot account can be created and configured using the [BotFather](https://core.telegram.org/bots#6-botfather).

To do this, start a new conversation in your Telegram app (we recommend the desktop app for this) by entering

```Telegram
@BotFather
```

into the search bar on the *Chats* page and pressing *Enter*.

Then create a new bot by sending

```Telegram
/newbot
```

to the *BotFather*.

You will be asked to provide:
- a *name* for your bot
- a *username* for your bot

The *name* can be choosen freely the *username* must:
- be unique to Telegram
- end with `bot`

You will then receive an API token (a secret password that allows your bot to connect to Telegram). Save this token somewhere safe, as it will be required later during the bot configuration process.


### Configure the Telegram Bot

Next, configure your bot commands.

> **NOTE:** Versions after `v3.0.0` show their commands in the menu next to the text field by themselves. You only need this step for `v3.0.0`, or if you want your own descriptions, e.g. in another language. The bot keeps the order and descriptions of your menu, adds missing commands and leaves out those that do not work in your study. Restart the bot after changing the menu.

First, send your bot's username to the *BotFather* with '@' as a prefix:

```Telegram
@<username>
```

Than send the following commands to the *BotFather* (they can all be sent in a single message):

```Telegram
subscribe - subscribe to the survey
unsubscribe - unsubscribe from the survey
help - send me help
survey - send me a daily survey
```

> You can replace the descriptions on the right side with text of your choice.


### configure custom commands
To configure custom commands for your bot use (this feature of Telegram bots is not needed right now):

```Telegram
/setcommands
```

## Next Step

[Install the Telegram Survey Bot Tool](https://github.com/FinnWilden/Telegram-Survey-Bot/wiki/Download-Precompiled)


## Common Issues
