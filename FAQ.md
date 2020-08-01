## FAQ

`I added a command to the whitelist, but it's not displaying in tab completer!`

Autocompleter will only display commands that are registered on the server. Make sure the command you added exists.

`I don't want any tab completion!`

You can either use permission plugin to deny _commandwhitelist.commands.default_ or remove all items from the default list and change the default line to 'default: []'

`I can't use any commands I added to custom whitelist in config!`

Use permission plugin to give yourself 'commandwhitelist.commands.<name_from_config>'

`I can still see and can use bungeecord commands!`

To block bungeecord commands you need to put this plugin on bungeecord server and configure it for that. There is no workaround for this.

`Some commands I put in whitelist still display command denied message!`

If this happens, the plugin doesn't register the aliases correctly. Use bukkits commands.yml instead of built-in plugin aliases.