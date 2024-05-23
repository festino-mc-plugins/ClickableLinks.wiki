## Functionality

Can deal with:  
* Inline commands  
`use /help`, but not `use/help`  
* Dot+command  
`./help`, but not `use ./help`  
* Commands with arguments (uses [copyable text](https://github.com/festino-mc-plugins/ClickableLinks/wiki/Copyable-text) syntax and has higher priority)  
`,,/say test,,`, if the starting and ending quotes are `,,`  

The plugin will check if the command exists in Bukkit.  
For example, if there are no other plugins, the message `./fill` will be affected, but not `./ignore`.

## Configuration

`enable-commands: <false/true>`  
`format-commands: <format>`, with default `'&n%s'`: `&n` is for `§n` (underlining code), and `%s` is for url from the message  
`tooltip-commands: <format>`, with default `Copy command`  
`commands-remove-starting-dot: <false/true>`, if enabled, replaces `./command` with `/command` if and only if it is at the beginning of the message  
`commands-run-on-click: <false/true>`, if enabled, clicking on a command will run the command, otherwise will suggest the command

## Permissions

`clickablelinks.use.commands`  