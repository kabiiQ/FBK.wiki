# 📺 Livestream/Video Upload Tracker

> ❗️ **Warning regarding multiple site trackers**
> 
> The bot will not be able to always guess the site you are trying to track. In this case, you will need to specify the site name, track using a full profile URL, or set the default for the channel using the [tracker](https://github.com/kabiiQ/FBK/wiki/Configuration#overriding-the-default-website-for-track-with-the-tracker-command) command.

#### ⚙️ Currently supported websites: 
- Twitch

- YouTube (Live streams and/or regular uploads)

- TwitCasting

- ~~Twitter Spaces~~ (NOT YET FUNCTIONAL)

# User Commands

> 🔒 By default, channel moderators (Manage Messages permission) can track streams. Tracking can be enabled for all users by running `feature lock disable`. You may want to disable the other tracker types (anime, twitter) using the `feature` command for this use-case.

| Command | Description | Usage Examples
| ---     | ---         | ---
| track | Track a livestream in the current channel. <br /> If possible, the bot will assume the target to be tracked. If a YouTube channel ID is provided, the bot will assume **YouTube** is the target. <br /> <br />If a username is provided, the bot will assume another enabled tracker, such as **Twitch** or **Twitter**, was the intended target. <br /> Generally, YouTube channels can **NOT be tracked by username**. New YouTube "usernames" are not directly searchable through the YouTube API. <br />A YouTube URL such as `http://youtube.com/c/kabiiTV` will **NOT WORK**. Ensure you are using the 24-digit channel ID, for example `UC023Ti_L0wTJo6os1Bmuaew` <br/><br/> (Technically, very old YT channels with true usernames are trackable by name: `track yt LinusTechTips` will work) | `track kabiiTV` <br />`track twitch kabiiTV` <br /> `track https://twitch.tv/kabiitv` <br /><br />`track UCXuqSBlHAE6Xw-yeJA0Tunw` <br /> `track https://www.youtube.com/channel/UCXuqSBlHAE6Xw-yeJA0Tunw` <br /><br /> `track twitcasting username` <br />`track https://twitcasting.tv/username` <br /><br /> ~~`track spaces irys_en`~~
| untrack | Untrack a livestream in the current channel. | `untrack kabiiTV` <br /> `untrack twitch kabiiTV` <br /> `untrack https://twitch.tv/kabiiTV` <br /> (... see `track` command for more syntax)
| trackvid | (YouTube-specific) Track a specific upcoming YouTube livestream and receive a ping reminder when it goes live. Optionally specify a role name or ID to instead ping a role when this stream goes live. | `trackvid 7Ltt-dTAUKH` <br /> `trackvid 7Ltt-dTAUKH Yall` (To ping role "Yall")
| twitch | (Twitch-Specific) View current Twitch stream information. This type of message will not update or otherwise 'track' the livestream. | `twitch` <br /> `twitch dyrus`

## Quick Setup Example

![](https://i.imgur.com/HJ38kW7.png)


# 🔔 Pinging a Role with `setmention`

To have a role mentioned when a channel goes live or uploads a video (YT), you can use `setmention`. 

The role must already exist. This allows you to use an existing role in your server or create a new one for this purpose before running this command.

Twitch/TwitCasting streams will currently not ping when going live if it was pinged in the last 6 hours.

Usage: `setmention (twitch/yt) <stream ID> <role name/ID or "none" to remove>`
The site name may not need to be specified unless it can not be automatically determined, as described above in the `track` command.

Example: `setmention kabiiTV Live` to mention the role `Live` when tracked Twitch stream `kabiiTV` goes live. 

Example: `setmention UC1opHUrw8rvnsadT-iGp7Cg Aqua ⚓` to mention the role `Aqua ⚓` for their YouTube activities.

Example: `setmention kabiiTV none` to no longer mention and role when `kabiiTV` goes live. 


# ❗❗ YouTube Tracker Configuration with `youtube`

> ❗ In addition to **live streams**, the **YouTube** tracker can also post notifications when videos are uploaded or when scheduled streams are approaching. 

The settings specific to YouTube channel tracking can be configured using the `youtube` command. This command requires the `Manage Channel` permission in the current channel, and  works the same as other [[Configuration Commands]]. For example, **youtube list** will view the current settings without editing, and **youtube** on its own will provide an **interactive embed**.

| Property Name | Description | Type | Default Value
| ---           | ---         | ---  | ---
| streams | If enabled, a notification will be made when tracked channels go live on YouTube. | `toggle` | `enabled`
| uploads | If enabled, a notification will be made when tracked channels post/upload a new video to YouTube. | `toggle` | `enabled`
| premieres | If enabled, a notification will be made when a premiere begins on a tracked channel. | `toggle` | `enabled`
| creation | If enabled, a notification will be made when tracked channels create and initially schedule a future live stream event. | `toggle` | `false`
| upcoming | If this value is set, a notification will be made when a tracked channel has an upcoming stream within the specified `duration`. For example, set `upcoming` to `1h` to include any streams going live in the next hour. Use `youtube upcoming reset` to reset this value and disable the summary feature. | `duration` | not set
| upcomingChannel | If this value is set, `notice` and messages from the current channel will instead be posted into an alternate channel. To set this value, use `youtube upcomingchannel #targetChannel`. To revert this and deliver `upcoming` messages to the normal tracker channel, use `youtube upcomingchannel remove`. | `text channel` | not set

# Stream Notification Configuration

Configuration for the livestream tracker is accessible through the **streamcfg** command. This command works the same as other [[Configuration Commands]]. For example, **streamcfg list** will view the current settings without editing, and **streamcfg** on its own will provide an **interactive embed**.

> 🔓 Modifying the livestream tracker configuration only affects the **current channel**, and requires the `Manage Channel` permission.

These settings are all of type `toggle` and allow you adjust the content included in the livestream announcement message.

| Property Name | Description | Default Value
| ---           | ---         | ---
| thumbnail | If enabled, the stream announcement will feature a stream thumbnail. | `enabled`
| summary | If enabled, stream announcements will be changed to a stream summary when the stream ends. <br />If disabled, the announcement will be deleted when the stream ends. | `enabled`
| viewers | If enabled, the stream summary will include the peak and average viewer counts. <br /> **summary** must be enabled. | `enabled`
| game | If enabled, the stream summary will include the stream's ending game. <br /> **summary** must be enabled. Twitch only. | `enabled`
| pingRoles | When enabled, the `setmention` config in this server will be used for streams in this channel. If a channel has an assigned role, it will be pinged when the stream goes live (this is the default behavior). Only disable this if, for example, you have the same streams tracked in multiple channels and only want pings in one channel. | `enabled`
| pin | If enabled, active stream summaries will be pinned in the channel (bot must have Manage Messages permission) | `disabled`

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

Remember that the channel name will be formatted as `<prefix><live marks><suffix>`.

Usage: `streamcfg set <target stream> <emoji>`

Example: `streamcfg set UCdn5BQ06XqgXoAxIhbqw5Rg 🌽`

If you wish to stop representing a specific stream: `streamcfg set <target stream> none`

You can view existing configurations using `streamcfg marks`.

## Quick `rename` Setup

![](https://i.imgur.com/gYvPlbk.png)

<br />

<hr />

# Listing Tracked Streams with `tracked`

The `tracked` command will list all ;track'ed targets (yt, twitch, myanimelist).

<br /><hr />

# Twitch Demonstration
## Stream Notification Example

![](https://i.imgur.com/BtOEWRP.png)

## Post-stream `summary` (with `setmention` configured)

![](https://i.imgur.com/yTAKxS6.png)

# YouTube Demonstration 

## Stream Notification Example

## Post-stream `summary` (with `setmention` configured)

![](https://i.imgur.com/Ke6KrMu.png)