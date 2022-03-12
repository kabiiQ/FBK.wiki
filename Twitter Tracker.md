# 📭 Twitter Tracker

> ❗️ **Warning regarding multiple site trackers**
> 
> The bot will not be able to always guess the site you are trying to track. In this case, if a username was provided with an @ before it the bot would assume Twitter, otherwise it would assume Twitch. You will need to specify the site name, track using a full profile URL, or set the default for the channel using the [tracker](https://github.com/kabiiQ/FBK/wiki/Configuration#overriding-the-default-website-for-track-with-the-tracker-command) command.

The Twitter tracker is a feature that, when enabled, allows users to track any Twitter feed and share updates in the server.

# User Commands

> 🔒 By default, channel moderators (Manage Messages permission) can track Twitter feeds. Tracking can be enabled for all users by running `feature lock disable`. You may want to disable the other tracker types (anime, streams) using the `feature` command for this use-case.

| Command | Description | Usage Example
| ---     | ---         | ---
| track | Track a Twitter feed in the current channel. If multiple trackers are enabled in this channel, Twitter can be targeted by prefixing the username with an @ or a Twitter profile link. | `track @YourTwitterHandle` <br /> `track twitter YourTwitterHandle` <br /> `track https://twitter.com/YourTwitterHandle/`
| untrack | Untrack a Twitter feed in the current channel. | `untrack YourTwitterHandle` <br /> ...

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
| mediaOnly | if enabled, ONLY Tweets containing media will be posted. Text-only Tweets will be dropped completely. This applies to all Tweets automatically posted in the current channel, including re-tweets. | `disabled`
| translate | If enabled, a translation will be automatically requested for Tweets posted by the bot. This feature may be restricted in the future. | `disabled`
| stream | If enabled, Tweets will be recieved faster. (for high priority feeds only please, this is experimental and if enabled for a large number of feeds this will need to be restricted) | `disabled`

# 🔔 Pinging a Role for Tweet activity with `setmention`

To have a role mentioned when an account sends a new Tweet, you can use `setmention`. 

Currently there is no configuration for which types of Tweets will mention, it is designed such that if a role ping is configured, any Tweets (including quote and replies, but NOT retweets), will ping the assigned role. Let me know if you have a use case for this to be configurable. Currently, it could still be done with 2 channels combining a combination of enabling only certain Tweet types in one channel using `twitter`, and disabling pings in the other channel `twitter pings disable`, but there is no direct configuration. 

The role must already exist. This allows you to use an existing role in your server or create a new one for this purpose before running this command. 

Usage: `setmention @<username> <role name/id or "none" to remove>`

Example: 

`setmention @ninomaeinanis Tweet Alerts`

`setmention twitter ninomaeinanis Tweet Alerts`

# Twitter Spaces 

For notifications when Twitter Spaces from specific users are live, the livestream tracker module is used instead. More information is available on the [Livestream Tracker](https://github.com/kabiiQ/FBK/wiki/Livestream-Tracker) page, but the basic command is: `track spaces username`.

This is seperated to allow use of other 'stream' features, such as `setmention` to ping specifically for Spaces being live, as well as to allow channel renaming during live events.

# Quick Setup

![](https://i.imgur.com/nrcE12f.png)