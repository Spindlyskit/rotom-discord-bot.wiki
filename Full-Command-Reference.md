| Group | Command | Syntax | Description | Required Rank |
| ------------- | ------------- | ------------- |  ------------- |  ------------- |
| commands | groups  | groups | Lists all command groups | N/A  |
| commands | enable | enable \<command/group> | Enables a command or command group in the server that it is run in or globally if run in DM | Server or Bot owner |
| commands | disable | disable \<command/group> | Disables a command or command group in the server that it is run in or globally if run in DM | Server or Bot owner |
| commands | reload | reload \<command/group> | Reloads a command or command group | Bot owner |
| commands | load | load \<command> | Loads a new command | Bot owner |
| commands | unload| unload \<command> | Unloads command | Bot owner |
| commands | owneroverwrite | owneroverwrite \<boolean> | Sets weather the bot owner should bypass permission checks globally | Bot 
| info | credits | credits | Show bot credits | N/A |
| info | data | data \<pokemon/item/move/ability> | Get details on a pokemon/item/move/ability/nature. | N/A |
| info | learn | learn \<pokemon> \<move> | Check if a pokemon can learn a move | N/A |
| info | weak | weak \<pokemon> [boolean] | Check a pokemon's weaknesses. If the boolean is true 1x values will be shown! | N/A |
| util | help | help [command] | Displays a list of available commands, or detailed information for a specified command. | N/A |
| util | prefix | prefix [value] | Shows or sets the command prefix. | N/A for getting. Server owner for setting. |
| util | ping | ping | Checks the bot's ping to the Discord server. | N/A |
| util | eval | eval \<code> | Executes JavaScript code. | Bot owner |
| util | giveaway | giveaway [arg1...arg7] | Commands for giveaways. Detailed on giveaways page! | See [giveaways page](https://github.com/Spindlyskit/showdown-discord-bot/wiki/Giveaways) for details. |
| util | join | join \<chat> | Join a group chat with the name specified. | N/A |
| util | leave | join \<chat> | Leave a group chat with the name specified. | N/A |
| voice | embed | embed \<title> \<description> [color] [image] | Embed a message. | + |
| driver | creategroupchat | creategroupchat \<name> [nsfw] | Create a group chat. | % |
| driver | mute | mute \<member> [time] [reason] | Mute a member for x minutes. | % |
| driver | unmute | unmute \<member> | Unmute a member. | % |
| driver | groupchatcategory | groupchatcategory \<category> | Set the group chat category. | & |
| mod | roomwhitelist | roomwhitelist \<member> | Alllow a user to see the channel this command is used in. | @ |
| mod | roomban | roomban \<member> | Prevent a member from seeing the channel this command is used in. | @ |
| mod | roomunban | roomunban \<member> | Unban a member from the channel this command is used in. | @ |
| mod | createrole | createrole \<name>eate a role. | @ |
| mod | modchat | modchat \<rank> | Set modchat. | @ |
| mod | prune | prune \<integer> | Delete x messages. | @ |
| mod | promote **OR** \<rank> | \<rank> \<member> **OR** promote \<member> \<rank> | Promote a user to a rank. | @ as well as at least the rank you are promoting to/from. |
| leader | declare | declare \<channel> \<title> \<description> [color] [image] | Anonymously announces a message. | & |
| leader | quickdeclare | quickdeclare \<channel> \<message> | Anonymously announces a message. | & |
| admin | forcecreaterole | forcecreaterole \<name> \<position> [color] [permissions] [hoist] [mentionable] | Force create a role. | ~ |
| admin | forcedeleterole | forcedeleterole \<name> | Force delete a role. | ~ |
| admin | forcerole | forcerole \<member> \<role> | Add a member to a role. | ~ |
| admin | forceunrole | forceunrole \<member> \<role> | Remove a member from a role. | ~ |
| admin | init | init \<administratorrole> \<leaderrole> \<botrole> \<moderatorrole> \<driverrole> \<voicerole> | Initial bot setup. | ~ |