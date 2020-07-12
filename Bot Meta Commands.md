# Bot Information Commands

Bot status and meta information.

# ❓ FBK Wiki Link

The `help` command provides a link to this wiki. 

# Command Information
The **`command`** command displays information on the bot's commands themselves. Commands are searcahed by name. 

Command information provided:
- A link to the command's wiki page (if available)
- All usable aliases for this command
- If the command is currently enabled (using that server's current blacklist or whitelist settings)
- A link to the command's source code 

Usage: `command <command name>`

Commands can be searched by any alias. 

# Ping

The `ping` command displays the **bot's ping to Discord** and has nothing to do with **your ping**. The command is used to test basic bot responsiveness. <br /> <br /> The **command response time** will likely be a higher number than you may see on other bots. This is the time between what Discord reports for your command message being sent, and the bot's response being sent. This may spike for many reasons including Discord API lag spikes.

Command: `ping`

# Bot Info Command

The `bot` command displays basic bot information: 
- Bot uptime 
- Guild count
- Current version number.

Command: `bot`