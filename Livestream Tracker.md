# 📺 Livestream Tracker

> 🛑 **This feature needs to be enabled per-channel** 🛑
> 
> To enable the livestream tracker in the current channel, a channel moderator can simply execute the command **feature stream enable**. To learn more about changing the bot's configurations check out Configuration Commands. 

> ❗️ **Warning on overloading channel features**
> 
> If multiple trackers (ex. 'anime' AND 'streams') are used, it is recommended to keep them enabled in seperate channels. If enabled in a single channel, the bot will not be able to always guess the site you are trying to track. In this case, you will need to specify the site name, track using a full profile URL, or use the [usetracker](https://github.com/kabiiQ/FBK/wiki/Configuration#overriding-the-default-website-for-track-with-the-usetracker-command) command.

The livestream tracker is a feature that, when enabled, allows users to track any livestream located on a supported website and share updates with their friends in the server. 

#### ⚙️ Currently supported websites: 
- Twitch

- YouTube

# User Commands

> 🔓 Once the feature is enabled in a channel, any user can track livestreams in that channel. You can limit the users who have access by creating a channel for streams and restricting the `Send Messages` Discord permission.

| Command | Description | Usage Example
| ---     | ---         | ---
| track | Track a livestream in the current channel. <br /> If possible, the bot will assume the target to be tracked. If a YouTube channel ID is provided, the bot will assume **YouTube** is the target. If a username is provided, the bot will assume **Twitch** is the target, if not specified. | `track kabiiTV` <br /> `track UCXuqSBlHAE6Xw-yeJA0Tunw` <br /> `track yt LinusTechTips` <br /> `track https://twitch.tv/kabiitv`
| untrack | Untrack a livestream in the current channel. | `untrack kabiiTV` <br /> `untrack twitch kabii` <br /> `untrack https://twitch.tv/kabiiTV`
| follow | "Follow" a tracked livestream. You will be assigned a role that will be mentioned when the stream goes live. <br /> This requires the bot to have the `Manage Roles` permission. <br /> <br /> If the server has a **default** stream, users can use this command without specifying the stream name, and can use the command in any channel. | `follow` (to follow **default** channel) <br /> `follow kabiiTV` <br /> `follow UCXuqSBlHAE6Xw-yeJA0Tunw`
| unfollow | Un-"follow" a tracked livestream if you no longer wish to be mentioned when the stream goes live. Removes the relevant role from you. | `unfollow` (to unfollow **default** channel) <br /> `unfollow kabiiTV` <br /> `unfollow UCXuqSBlHAE6Xw-yeJA0Tunw`
| twitch | View current Twitch stream information. This type of message will not update or otherwise 'track' the livestream. | `twitch` <br /> `twitch dyrus`

## Quick Setup Example

![](https://i.imgur.com/fo2pl7k.png)

# Content Creator Example: Setting a Default Channel

For some servers relating to a content creator, it is likely more useful to restrict livestream announcements to your own stream.

To set up the bot for this use case, enable the `stream` feature in your stream announcements channel (where members can not send messages), then `track` your stream in that channel. Users will not be able to track other streams if they can not talk in this channel.

Then, use the `setfollow` command detailed below to set your stream as the default. Users can now use the `follow` command in any channel to receive a mention when your stream goes live. 

The `setmention` command can be used if you have an existing role you would like mentioned instead of the initially empty bot-created role. 

# Default Channel Commands

| Command | Description | Usage Example
| ---     | ---         | ---
| setfollow | Set a stream as the **default** channel in this server. Users will be able to "follow" this channel by simply using the `follow` command in any channel. | `setfollow kabiiTV` <br /> `setfollow twitch kabiiTV` <br /> `setfollow none` 
| setmention | Set the role to be mentioned when a stream goes live. A new role is automatically created when a user follows a stream, so this command is not required unless you have an existing roile you would like to use for livestream announcements. <br /> | `setmention (twitch/yt) kabiiTV <role ID>` <br /> `setmention kabiiTV <role ID>`

## Example of 'default' follow target:

![](https://i.imgur.com/9x3ux8q.png)

# Configuration

Configuration for the livestream tracker is accessible through the **streamtracker** command. This command works the same as other Configuration commands. For example, **streamtracker list** will view the current settings without editing. 

> 🔓 Modifying the livestream tracker configuration only affects the **current channel**, and requires the `Manage Channel` permission.

These settings are all of type `toggle` and allow you adjust the content included in the livestream announcement message.

| Property Name | Description | Default Value
| ---           | ---         | ---
| thumbnail | If enabled, the stream announcement will feature a stream thumbnail. (Twitch/YT) | `enabled`
| summary | If enabled, stream announcements will be changed to a stream summary when the stream ends. <br />If disabled, the announcement will be deleted when the stream ends. (Twitch/YT) | `enabled`
| peak | If enabled, the stream summary will include the peak viewer count. <br /> **summary** must be enabled. (Twitch only) | `enabled`
| average | If enabled, the stream summary will include the average viewer count. <br /> **summary** must be enabled. (Twitch only) | `enabled`
| title | If enabled, the stream summary will include stream's ending title. <br /> **summary** must be enabled. (Twitch only) | `enabled`
| game | If enabled, the stream summary will include the stream's ending game. <br /> **summary** must be enabled. (Twitch only) | `enabled`

## Stream Notification Example

![](https://i.imgur.com/BtOEWRP.png)

## Post-stream `summary` (with `setmention` configured)

![](https://i.imgur.com/2Z4BASd.png)