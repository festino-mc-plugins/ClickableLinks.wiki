## Functionality

Example:  
`,,copy me,,`, if the starting and ending quotes are `,,`  

If `copyable-text-begin-quotes` or `copyable-text-end-quotes` is empty, the feature will be disabled.  
If commands are enabled and the quoted content starts with a valid command, it will produce a command (with its format and tooltip).  

## Configuration

`enable-copyable-text: <false/true>`  
`format-copyable-text: <format>`, with default `'&n%s'`: `&n` is for `§n` (underlining code), and `%s` is for url from the message  
`tooltip-copyable-text: <format>`, with default `Copy text`  
`copyable-text-begin-quotes: <string>`, with default `',,'`  
`copyable-text-end-quotes: <string>`, with default `',,'`  


## Permissions

`clickablelinks.use.copyable`  