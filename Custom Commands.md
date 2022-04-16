# 🔁 Custom Commands 

Custom commands are simple commands that post a message of your choice (they simply echo your selected message to your users). Anyone in your server can use the command.

> 💡 For a content creator Discord, this may be a "youtube" command linking your channel. For a community with a Minecraft server, this may be an "ip" command containing the server IP or whitelist instructions. 

# Creating a Command 

> 🔒 Custom commands are usable throughout the Discord server are require moderator permissions (`Manage Messages`) to edit.

Custom commands can be added with the `/customcommand add` command.

> ❗ Options with * are required for the command.

| Command Option | Description
| ---            | ---
| command(*) | The /name of the new custom command.
| response(*) | The text that will be sent when this command is used.
| description | The description for this new custom command as shown in Discord.
| private | If set to True, this command will be sent as a message that only the user running it can view.

## Example:

![](https://i.imgur.com/aZIkvjc.png)
![](https://i.imgur.com/Xq8x0EU.png)
![](https://i.imgur.com/3i7EDmi.png)

# Removing a Command with `removecommand`

> ❓ You can only remove commands which created using `addcommand`. If you want to "remove" an existing bot command such as `remind`, for any reason, see [Using a Command Blacklist or Whitelist](Configuration#using-a-command-blacklist-or-whitelist). 


Usage: `/customcommand remove [name=minecraft]`

# Listing Existing Commands with `customcommands`

Usage: `/customcommand list`