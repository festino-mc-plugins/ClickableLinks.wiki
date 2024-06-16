## Why ClickableLinks?

Bukkit removed this feature in 1.19.1 due to [vanilla changes](https://www.minecraft.net/ru-ru/article/minecraft-1-19-1-pre-release-6).

Also, the original [Bukkit code](https://hub.spigotmc.org/stash/projects/SPIGOT/repos/craftbukkit/browse/src/main/java/org/bukkit/craftbukkit/util/CraftChatMessage.java) has some issues: no URL-escaping, only latin letters in domains, invalid IPv4, TLD of length 2-4 (no .museum or .vodka). These issues probably were inherited from the [vanilla parser 1.5.x-1.6.x](https://bugs.mojang.com/browse/MC-18898).  

## Features

* [Clickable links](https://github.com/festino-mc-plugins/ClickableLinks/wiki/Clickable-links)
* [Clickable/copyable commands](https://github.com/festino-mc-plugins/ClickableLinks/wiki/Clickable-commands)
* [Copyable text](https://github.com/festino-mc-plugins/ClickableLinks/wiki/Copyable-text)

The plugin affects:  
* chat messages  
* /me and /say commands  
* whisper commands /w, /msg, /tell (optional)  

Preserves format, e.g.  
* client translation of whisper messages ("You whisper to %s: %s" in English, "Вы прошептали %s: %s" in Russian, etc)  
* prefixes, suffixes and colors in LuckyPerms x Vault x EssentialsX Chat  
* prefixes and colors in TownyChat  

If a plugin provides its own whispering, you can disable whisper handling (`do-whisper: false`) or send clickable links in a separate message (`whisper-separate-message: true`).  

[BETA] Using ProtocolLib, the plugin is compatible with other message-modifying plugins. If `modify-packets: true`, it will intercept messages and resend them with new click and hover events.  

## Commands

### /links

Permission: `clickablelinks.configure`  

`/links reload` rewrites the configuration with the values ​​in `config.yml`  
`/links config <option>` prints the value of the configuration `option`  
`/links config <option> <value>` rewrites the value of the configuration `option` with `value` and overwrites `config.yml`  

## Configuration

### config.yml  
`log-debug-info: <false/true>`  
`do-whisper: <false/true>`  
`whisper-separate-message: <false/true>`  
`modify-packets: <false/true>` (requires ProtocolLib)  
And other options related to the corresponding features.

### lang.yml  
Message templates for command feedback.

## Permissions

`clickablelinks.configure`  
`clickablelinks.use.links`  
`clickablelinks.use.iplinks`  
`clickablelinks.use.commands`  
`clickablelinks.use.copyable`  