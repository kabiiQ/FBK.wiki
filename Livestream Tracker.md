# 📺 Livestream/Video Upload Tracker

> 🛑 **This feature needs to be enabled per-channel** 🛑
> 
> To enable the livestream tracker in the current channel, a channel moderator can simply execute the command **feature twitch enable** and/or **feature yt enable**. To learn more about changing the bot's configurations check out [[Configuration Commands]]. 
>
> If the bot does not have permissions to send messages in a tracker channel, the feature will be automatically disabled and can be manually re-enabled.

> ❗️ **Warning on overloading channel features**
> 
> If multiple trackers (ex. 'anime' AND 'twitch') are used, it is recommended to keep them enabled in seperate channels. If enabled in a single channel, the bot will not be able to always guess the site you are trying to track. In this case, you will need to specify the site name, track using a full profile URL, or use the [usetracker](https://github.com/kabiiQ/FBK/wiki/Configuration#overriding-the-default-website-for-track-with-the-usetracker-command) command.

The livestream tracker is a feature that, when enabled, allows users to track any livestream located on a supported website and share updates with their friends in the server. 

#### ⚙️ Currently supported websites: 
- Twitch: `feature twitch enable`

- YouTube (**Live streams and regular uploads**): `feature yt enable`

# User Commands

> 🔒 Once the feature is enabled in a channel, channel moderators (Manage Messages permission) can track streams. Tracking can be enabled for all users by running `feature lock disable`

| Command | Description | Usage Example
| ---     | ---         | ---
| track | Track a livestream in the current channel. <br /> If possible, the bot will assume the target to be tracked. If a YouTube channel ID is provided, the bot will assume **YouTube** is the target. If a username is provided, the bot will assume **Twitch** is the target, if not specified. | `track kabiiTV` <br /> `track UCXuqSBlHAE6Xw-yeJA0Tunw` <br /> `track yt LinusTechTips` <br /> `track https://twitch.tv/kabiitv`
| untrack | Untrack a livestream in the current channel. | `untrack kabiiTV` <br /> `untrack twitch kabii` <br /> `untrack https://twitch.tv/kabiiTV`
| trackvid | (YouTube-specific) Track a specific upcoming YouTube livestream and receive a ping reminder when it goes live. Optionally specify a role name or ID to instead ping a role when this stream goes live. | `trackvid 7Ltt-dTAUKH` <br /> `trackvid 7Ltt-dTAUKH Yall` (To ping role "Yall")
| twitch | (Twitch-Specific) View current Twitch stream information. This type of message will not update or otherwise 'track' the livestream. | `twitch` <br /> `twitch dyrus`

## Quick Setup Example

![](https://i.imgur.com/H7Sb8PU.png)

# ❗❗ YouTube Tracker Configuration with `youtube`

> ❗ In addition to **live streams**, the **YouTube** tracker can also post notifications when videos are uploaded or when scheduled streams are approaching. 

The settings specific to YouTube channel tracking can be configured using the `youtube` command. This command requires the `Manage Channel` permission in the current channel, and  works the same as other [[Configuration Commands]]. For example, **youtube list** will view the current settings without editing, and **youtube** on its own will provide an **interactive embed**.

| Property Name | Description | Type | Default Value
| ---           | ---         | ---  | ---
| streams | If enabled, a notification will be made when tracked channels go live on YouTube. | `toggle` | `enabled`
| uploads | If enabled, a notification will be made when tracked channels post/upload a new video to YouTube. | `toggle` | `enabled`
| premieres | If enabled, a notification will be made when a premiere begins on a tracked channel. | `toggle` | `enabled`
| creation | If enabled, a notification will be made when tracked channels create and initially schedule a future live stream event. | `toggle` | `false`
| summary | This feature does not function yet. | `duration` | `null`
| upcoming | If this value is set, a notification will be made when a tracked channel has an upcoming stream within the specified `duration`. For example, set `upcoming` to `1h` to include any streams going live in the next hour. Use `youtube upcoming reset` to reset this value and disable the summary feature. | `duration` | `null`
| `summaryChannel` | If this value is set, `notice` and `summary` messages will be posted into an alternate channel. To set this value, use `youtube summarychannel #targetChannel`. To revert this and deliver `upcoming` messages to the normal tracker channel, use `youtube summarychannel reset`. 


# Stream Notification Configuration

Configuration for the livestream tracker is accessible through the **streamcfg** command. This command works the same as other [[Configuration Commands]]. For example, **streamcfg list** will view the current settings without editing, and **streamcfg** on its own will provide an **interactive embed**.

> 🔓 Modifying the livestream tracker configuration only affects the **current channel**, and requires the `Manage Channel` permission.

These settings are all of type `toggle` and allow you adjust the content included in the livestream announcement message.

| Property Name | Description | Default Value
| ---           | ---         | ---
| thumbnail | If enabled, the stream announcement will feature a stream thumbnail. | `enabled`
| summary | If enabled, stream announcements will be changed to a stream summary when the stream ends. <br />If disabled, the announcement will be deleted when the stream ends. | `enabled`
| viewers | If enabled, the stream summary will include the peak and average viewer counts. <br /> **summary** must be enabled. | `enabled`
| game | If enabled, the stream summary will include the stream's ending game. <br /> **summary** must be enabled. | `enabled`

<hr />

# Automatic Channel Renaming

The bot can be configured to rename your Discord channel where streams are tracked and posted.

> ❗ When any streams are live, the channel name will be set to `<prefix><marks><suffix>`.
>
> When no tracked streams are live, the channel name will be reset. (configurable with `streamcfg notlive`)
>
> NOTE that the characters that can be used in Discord channel names are highly restricted. Most special characters (,./\\[]()!#$:+- (SPACES) and  many more) can not be in a channel name. However, emojis and various nonlatin characters do work. I do not have a full reference of disallowed characters, so if these are used the renaming will simply fail. The bot can not put any characters in a channel name which you are not able to do manually. 

## Enabling/Disabling Channel Rename Feature

The channel renaming feature is enabled using the command `streamcfg rename enable` in your `stream` channel where you have a channel tracked.

Conversely, `streamcfg rename disable` will turn the feature off in that channel.

<hr />

## Channel Renaming Configuration

The format of the channel name can also be customized using the `streamcfg` configuration command. As described above, running the **streamcfg** command on its own will provide an **interactive embed** for these settings. 

| Property Name | Description | Type | Default Value
| ---           | ---         | ---  | ---
| rename | If `enabled`, this channel will be renamed according to the tracked streams in this channel that are currently live. | `toggle` | `disabled`
| notlive | The name this channel should have when there are no streams live. Changing this will not update the channel name until all streams have ended. | `string` | The channel name at the time this feature was enabled
| prefix | The beginning of the channel name when streams are live. Use `reset` to make this blank if you do not want a prefix. | `string` | `🔴-live-`
| suffix | The end of the channel name when streams are live. Use `reset` to make this blank if you do not want a prefix (this is also the default behavior) | `string` | blank

## Setting Stream-Specific Characters/Emoji

For channels with multiple streams tracked, the best way to represent this is using emoji in the channel name to display which streams are live. Each stream's specific "mark" will be displayed in the channel name, after the `prefix`, when that specific stream is live.

Adding emoji to represent streams can be done with `streamcfg set`. 

Usage: `streamcfg set <target stream> <emoji>`

Example: `streamcfg set UCdn5BQ06XqgXoAxIhbqw5Rg 🌽`

If you wish to stop representing a specific stream: `streamcfg set <target stream> none`

You can view existing configurations using `streamcfg marks`.

## Quick `rename` Setup

![](https://i.imgur.com/gYvPlbk.png)

<br />

<hr />

# Content Creator Example: Setting a Default Channel

For some servers relating to a content creator, it is likely more useful to restrict livestream announcements to your own stream. 

To set up the bot for this use case, enable the `stream` feature in your stream announcements channel, then `track` your stream in that channel. 

Then, use the `setfollow` command detailed below to set your stream as the default. Users can now use the `follow` command in any channel to receive a mention when your stream goes live. It is generally more intuitive to instead set up a reaction-role to provide such a role. 

The `setmention` command can be used if you have an existing role you would like mentioned instead of the initially empty bot-created role. 

# Default Channel Commands

| Command | Description | Usage Example
| ---     | ---         | ---
| setfollow | Set a stream as the **default** channel in this server. Users will be able to "follow" this channel by simply using the `follow` command in any channel. | `setfollow kabiiTV` <br /> `setfollow twitch kabiiTV` <br /> `setfollow none` 
| setmention | Set the role to be mentioned when a stream goes live. A new role is automatically created when a user follows a stream, so this command is not required unless you have an existing roile you would like to use for livestream announcements. <br /> | `setmention (twitch/yt) kabiiTV <role ID>` <br /> `setmention kabiiTV <role ID>`

## Example of 'default' follow target:

![](https://i.imgur.com/9x3ux8q.png)

# Listing Tracked Streams with `tracked`

The `tracked` command will list all ;track'ed targets (yt, twitch, myanimelist).

<br /><br />

# Twitch Demonstration
## Stream Notification Example

![](https://i.imgur.com/BtOEWRP.png)

## Post-stream `summary` (with `setmention` configured)

![](https://i.imgur.com/2Z4BASd.png)

# YouTube Demonstration 

## Stream Notification Example

## Post-stream `summary` (with `setmention` configured)

![](https://i.imgur.com/Ke6KrMu.png)