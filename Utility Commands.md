# Reminders

Create timed reminders for yourself in a server channel or privately in DM.

## Commands

> 🔓 Reminders are not tied to any specific server and do not require any specific permissions.

> 🕑 Commands involving timestamps or a time duration use the same standard ***time format***. 

| Command | Description | Usage Examples
| ---     | ---         | ---       
| `remind` <br /> `remindme` | Create a timed reminder for yourself in the current channel using the standard FBK time format. <br /> Adding the `!dm` flag in the message will send the reminder in DM regardless of where the command is used. | `remind 6h Read chapter 10` <br /> `remind 1w New episode released` <br /> `remind 15m post meme`
| `cancel` | Cancel a reminder that is no longer needed. Requires the ID generated when the reminder was created. | `cancel 102`

# Temporary Voice Channels

> 🛑 **This feature needs to be enabled per-channel** 🛑
> 
> To enable temporary channel commands in the current channel, a channel moderator can simply execute the command **feature temp enable**. To learn more about changing the bot's configurations check out [[Configuration Commands]]. 

> 💡 Temporary voice channels will be created in the **same category as the text channel** in which the command is used. This should be considered when choosing a channel to enable the command in. Users creating a temporary channel receive permission to manage their own channel and move members out. 


If enabled, this feature enables users to create temporary voice channels that exist until all users leave the channel. The channel is then deleted. This feature may seem familiar if coming from TeamSpeak.

## Creating a temporary voice channel with `temp`

The `temp` command creates a temporary voice channel. You can optionally specify a name for the channel. **You must be in a voice channel yourself to use this command, as you will be moved to the new channel.**

Command: `temp (channel name)`

Example usage: `temp` 
To create a channel with the name `Overwatch`: `temp Overwatch`

# Screenshare

Simple command to quickly access Discord's DM screenshare in a server's voice channel. Generates a link usable in your current voice channel.

Usage: `share`