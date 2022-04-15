# Reminders

Create timed reminders for yourself in a server channel or privately in DM.

## Commands

> 🕑 Commands involving timestamps or a time duration use the same standard ***time format***. For example:
> `2m10s` for 2 minutes + 10 seconds
> `1h4m` for 1 hour + 4 minutes
> `1w3d2h` for 10 days + 2 hours

| Command | Description
| ---     | ---        
| `/remind` | Create a timed reminder for yourself in the current channel using the standard FBK time format. 
| `/cancel` | Cancel a reminder that is no longer needed. Requires the ID generated when the reminder was created. 

## Example

![](https://i.imgur.com/yCtZfAv.png)

# Temporary Voice Channels

> 🛑 **This feature needs to be enabled per-channel** 🛑
> 
> To enable temporary channel commands in the current channel, a channel moderator can simply execute the command **/feature tempvc Enabled**. To learn more about changing the bot's configurations check out [[Configuration Commands]]. 

> 💡 Temporary voice channels will be created in the **same category as the text channel** in which the command is used. This should be considered when choosing a channel to enable the command in. Users creating a temporary channel receive permission to manage their own channel and move members out. The bot also requires permission to create/drag users into that specific category.

If enabled, this feature enables users to create temporary voice channels that exist until all users leave the channel. The channel is then deleted. This feature may seem familiar if coming from TeamSpeak.

## Creating a temporary voice channel with `/temp`

The `/temp` command creates a temporary voice channel. You can optionally specify a name for the channel. **You must be in a voice channel yourself to use this command, as you will be moved to the new channel.**