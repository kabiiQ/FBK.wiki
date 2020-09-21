# 🔁 Echo Commands

"Echo" commands are simple commands that post a message of your choice (they simply "echo" your selected message to your users). Anyone in your server can use the command to access the information inside. 

> 💡 For a content creator Discord, this may be a "youtube" command linking your channel. For a community with a Minecraft server, this may be an "ip" command containing the server IP or whitelist instructions. 

# Creating a Command with `addcommand`

> 🔒 Echo commands are usable throughout the Discord server are require moderator permissions (`Manage Messages`) to edit.

Usage: `addcommand <command name> <message>`

For example: `addcommand yt https://youtube.com/mychannel` would create a command `yt` that anyone could run using your server's command prefix. (Run `;yt` if your server uses the default `;` command prefix). 

## Example:

![](https://i.imgur.com/mifQEAL.png)

# Removing a Command with `removecommand`

> ❓ You can only remove commands which created using `addcommand`. If you want to "remove" an existing bot command such as `remind` for any reason, see [Using a Command Blacklist or Whitelist](Configuration#using-a-command-blacklist-or-whitelist). 


Usage: `removecommand yt`

# Listing Existing Commands with `echocommands`

Usage: `echocommands`