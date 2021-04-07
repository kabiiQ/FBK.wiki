 # 🔧 General Bot Configuration

 > 📓 See the [Configuration Commands](https://github.com/kabiiQ/FBK/wiki/Configuration-Commands) page for more specific configuration options that are available.

# Changing Command Prefix and/or Suffix

> ❓ If you are unsure what the bot command prefix has been changed to in your server, the bot will always accept commands that start with a mention of the bot itself. **@FBK prefix** will display the current prefix for the server. 

You can change the bot's command prefix and suffix freely. Please change the prefix if it conflicts with other bot's commands or if you don't like the default prefix `;` (semicolon). 

| Command | Required Permissions | Description | Example Usage 
| ---     | ---                  | ---         | ---
| `prefix` | `None` | View the prefix for the current server. | `prefix`
| `prefix <new prefix>` | `Manage Guild` | Change the prefix for the current server. There must be a command selected. | `prefix ;` <br /> `prefix !`
| `suffix` | `None` | View the suffix for the current server. | `suffix`
| `suffix <new suffix>` | `Manage Guild` | Change the command suffix for the current server. The suffix can be removed entirely by specifying `none`. | `suffix desu` <br /> `suffix ok` <br /> `suffix none`

# Using a Command Blacklist or Whitelist

> 🔐 Modifying your server's command whitelist or blacklist requires the `Manage Guild` permission.

In general, features which have a more specific use must be manually enabled per channel or are locked to moderators initially (the trackers). However, if your server is simply not the place for certain unrestricted features, you can disable entire commands using a **command blacklist**. For further control, you can switch to a **command whitelist** (disabling all bot commands except those on the whitelist).

To further explain, by default the command **blacklist** is **enabled**, but **empty**, meaning that all commands are accessible, but still may be restricted (by channel feature settings and by user permissions). If a command is added to the blacklist, the bot will ignore the command before any other checks are done. 

> ❓ It may help you to check the command's `enabled` state with the meta-command `command`. 

Certain critical commands are exempt and can not be disabled. For example, the `whitelist` and `blacklist` commands themselves.

> ❗️ The following commands show the usage of the `blacklist` command. The `whitelist` command usage is identical but used for the whitelist. For example, `whitelist use` will disable the blacklist and enable the command whitelist.  

## Commands
| Command | Description | Usage Example
| ---     | ---         | ---
| `blacklist use` | Enable the command blacklist and disable the whitelist. <br /> The whitelist does not need to be cleared. <br /> This is the default bot setting. | 
| `blacklist add` | Add a command to the blacklist by name. If the blacklist is enabled, this command (and all its aliases) will be completely ignored. | `blacklist add serverinfo`
| `blacklist remove` | Remove a command from the blacklist, if it has been added. | `blacklist remove serverinfo`
| `blacklist view` | Display the current contents of the command blacklist. | `blacklist view` <br /> `blacklist list`
| `blacklist clear` | Remove all comamnds currently on the command blacklist and start fresh. | `blacklist clear` <br /> `blacklist reset`

# Overriding the Default Website for `track` with the `tracker` Command

The `track` command can be used to track events from multiple outside sites. See the [Anime List Tracker](https://github.com/kabiiQ/FBK/wiki/Anime-List-Tracker) or [Livestream Tracker](https://github.com/kabiiQ/FBK/wiki/Livestream-Tracker). 

Since multiple sites are targeted by the same command, the bot will not always be able to correctly assume the site you are trying to track. The site may be obvious, for example the format @username will always target Twitter, or the format of a 24-digit YouTube channel ID will always target YouTube. Other sites use generic usernames, for example there is no way to tell apart a `Twitch`, `Twitcasting`, or `MyAnimeList` username.

 The site can always be manually specified (`track twitcasting username`) or specified by URL (`track https://twitcasting.tv/username`), however it may make more sense to change the default for a channel. This can be done with the `tracker` command.

Usage: `tracker <site name>`

Example: `tracker MAL` to set the default tracker site to MyAnimeList, for a typical #anime channel. 