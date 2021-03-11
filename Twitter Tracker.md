# 📭 Twitter Tracker

> 🛑 **This feature needs to be enabled per-channel** 🛑
> 
> To enable the twitter tracker in the current channel, a channel moderator can simply execute the command **feature twitter enable**. To learn more about changing the bot's configurations check out [[Configuration Commands]]. 
>
> If the bot does not have permissions to send messages in a tracker channel, the feature will be automatically disabled and can be manually re-enabled.

> ❗️ **Warning on overloading channel features**
> 
> If multiple trackers (ex. 'twitter' AND 'twitch') are used, it is recommended to keep them enabled in seperate channels. If enabled in a single channel, the bot will not be able to always guess the site you are trying to track. In this case, if a username was provided with an @ before it the bot would assume Twitter, otherwise it would assume Twitch. In some cases, you will need to specify the site name, track using a full profile URL, or use the [usetracker](https://github.com/kabiiQ/FBK/wiki/Configuration#overriding-the-default-website-for-track-with-the-usetracker-command) command. 

The Twitter tracker is a feature that, when enabled, allows users to track any Twitter feed and share updates in the server.

# User Commands

> 🔒 Once the feature is enabled in a channel, channel moderators (Manage Messages permission) can track twitter feeds. Tracking can be enabled for all users by running `feature lock disable`

| Command | Description | Usage Example
| ---     | ---         | ---
| track | Track a Twitter feed in the current channel. If multiple trackers are enabled in this channel, Twitter can be targeted by prefixing the username with an @ or a Twitter profile link. | `track YourTwitterHandle` <br /> `track @YourTwitterHandle` <br /> `track twitter YourTwitterHandle` <br /> `track https://twitter.com/YourTwitterHandle/`
| untrack | Untrack a Twitter feed in the current channel. | `untrack YourTwitterHandle` <br /> ...

## Quick Setup Example

![](https://i.imgur.com/WSvUdv6.png)

# Twitter Feed Notification Configuration

Configuration for the Twitter tracker is accessible through the `twitter` command. This command works the same as other [[Configuration Commands]]. For example, **twitter list** will view the current settings without editing, and **twitter** on its own will provide an **interactive embed** to set up the tracker.

> 🔒 Modifying the Twitter tracker only affects the **current channel** and thus requires the `Manage Channel` permission.

> 🙈 If you want to display the contents of Tweets marked as NSFW/'potentially sensitive', you must mark the channel NSFW in its channel settings within Discord.

These settings are all of type `toggle` and allow you to adjust the content included in the notification message when a Twitter feed is updated.

| Property Name | Description | Default Value
| ---           | ---         | ---
| tweets | If enabled, an update will be posted when tracked Twitter feeds post a `normal Tweet`. | `enabled`
| quote | If enabled, an update will be posted when tracked Twitter feeds `quote tweet` other users. | `enabled`
| reply | If enabled, an update will be posted when tracked Twitter feeds post a `reply` to a Tweet. | `disabled`
| rt | If enabled, an update will be posted when tracked Twitter feeds retweet other users. | `disabled`
| translate | If enabled, a translation will be automatically requested for Tweets posted by the bot. This feature may be restricted in the future. | `disabled`