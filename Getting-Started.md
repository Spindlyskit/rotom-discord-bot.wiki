Showdown was originally build for the [hazard control discord server](https://discordapp.com/invite/SECWcZc) however it is now available to everyone. To add the bot to your server click [here!](https://discordapp.com/oauth2/authorize?client_id=372780979145801729&scope=bot&permissions=66186303)

## Initialisation
Once the bot is in your server you need to do a few things to set it up correctly. If you want to use all of the bots features (pokédex, giveaways, moderation ect.) you need to use the `!init` command. Simply send `!init` to a channel the bot can see and input values when prompted (this requires administrator server permission)!

If you just want to use informational commands send the following commands in any order:
```
disable opt
disable voice
disable driver
disable mod
disable lead
disable admin
disable rowner
disable util
```
This will disable all commands except `!credits`, `!data`, `!learn` and `!weak`.

## Group chat creation
If you want to allow drivers(%) and above to create group chats you must setup a category. Create a new category with any name and then run the command `!groupchatcategory <category name>`. Drivers can now use `!creategroupchat <name> [nsfw]` to create a special private channel!