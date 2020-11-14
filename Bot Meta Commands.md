# Bot Information Commands

Bot status and meta information.

# Command Information
The `help` command displays information on the bot's commands themselves. Using the **help** command on its own will provide a link to this wiki. Commands can also be searched by name.  

Wiki link command usage: `help`

Specific command wiki link: `help <command name>`

Commands can be searched using any alias. 

Command information provided:
- **A link to the command's wiki page**
- All usable aliases for this command
- If the command is currently enabled (using that server's current blacklist or whitelist settings)
- A link to the command's source code 

# Ping

The `ping` command displays the **bot's ping to Discord** and has nothing to do with **your ping**. The command is used to test basic bot responsiveness. <br /> <br /> The **command response time** will likely be a higher number than you may see on other bots. This is the time between what Discord reports for your command message being sent, and the bot's response being sent. This may spike for many reasons including Discord API lag spikes.

Command: `ping`

# Bot Info Command

The `bot` command displays basic bot information: 
- Bot uptime 
- Guild count
- Current version number.

Command: `bot`