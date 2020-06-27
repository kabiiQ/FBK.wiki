# ⚙️ Configuration Commands

> 💡 All the following configuration commands are functionally similar and are used the same way. They have a number of properties that can be modified for your specific server. 

# Command Usage

Configuration commands accept the following types of input:

### **Basic Command Usage Example**

Using a configuration command by itself will provide an interactive embed you can use to view and modify its settings. **For example**, the configuration command containing channel features is `config`. Running the `config` command on its own is the basic usage of the command.

### **Advanced Command Usage**

> ❗️ The following examples continue to use the `config` command as an example, but the command syntax is the **same for all configuration commands listed below**. ❗️

> ❓ If you are confused with the advanced command usage, the basic command usage above will provide you with all the options you need. Power users may find the advanced syntax more convenient. As you may see in this wiki for example, it is quicker and easier to explain enabling the music bot in a channel with the advanced syntax, as **config music enable**.

To list the current settings inside the `config` command without changing them, you would use `config list`. This would provide you with the features currently enabled in that channel.

To view the current value of a specific setting within `config`, for example `music`, you would use `config music`. 

To manually set the value of a specific setting within `config`, for example `music`, you would use `config music enable`, 

> ✋ `config music true`, `config music 1`, or `config music toggle` would also accomplish this. 

### **Property types** 
As you may expect, different configuration properties take different types of values. 

The majority of configuration settings will be the `toggle` (boolean) type, and the setting can be either `enabled` (true) or `disabled` (false).

Some properties may take a `string`, allowing you to set any custom message you want.

Some properties may take a `number`.


<br />

# The `config` Command

The `config` command is used to modify the optional features enabled in a specific channel.

These optional features are disabled by default. 

## Available options in `config`:
| Setting | Description | Type | Default Value
| ---  | ---         | ---  | ---
| anime | Enables the anime list tracker feature in this channel, allowing users to track their anime lists and have any updates posted automatically in the channel by the bot. | `toggle`  | `disabled`
| stream | Enables the livestream tracker feature in this channel, allowing users to track any livestream on a supported platform (Twitch, Mixer) and have information posted in this channel when those streams are ilve. | `toggle` | `disabled`
| music | Enables music bot commands to be used in this channel. | `toggle` | `disabled`
| temp | Enables temporary voice channel creation from the **temp** command in this channel. | `toggle` | `disabled`
| log | Enables moderation logs in this channel. This is automatically enabled through the **log** command, so this property should not be touched unless you want to disable all logs to a channel. | `toggle` | `disabled`* (automatic)

# The `musicbot` Command

`musicbot` allows you to configure settings that directly affect the behavior of the music bot feature. 

# LINK TO MUSIC BOT PAGE

# The `listtracker` Command

`listtracker` allows you to configure the anime/manga list tracker **for a specific Discord channel**, changing what types of list updates trigger a bot message to be sent. 

# LINK TO ANIME TRACKER PAGE

# The `log` Command

`log` allows you to register a channel to receive moderation logs, and add or remove which types of logs will be sent to it.

# LINK TO LOG COMMAND

# The `streamtracker` Command

The `streamtracker` command allows you to configure the livestream tracker **for a specific Discord channel**, allowing you to change the stream information included in the bot message.

# LINK TO LIVESTREAM FEATURE

# The `serverconfig` Command

The `serverconfig` (or `guildfeatures`) command provides access to certain Discord server-wide features that you may want to edit for your specific server needs.

## Available options in `serverconfig`:

| Setting | Description | Type | Default Value
| ---  | ---         | ---  | ---
| reassign | This feature reassigns users their previous roles if they leave and rejoin your server. | `toggle` | `disabled`
| urlinfo | If a Twitch channel is linked, this feature posts information on URLs posted in Twitch chat. | `toggle` | `disabled`