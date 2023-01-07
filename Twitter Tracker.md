# 📭 Twitter Tracker 

> ❗️ **Warning regarding multiple site trackers**
> 
> The bot will not be able to always guess the site you are trying to track. In this case, if a username was provided with an @ before it the bot would assume Twitter, otherwise it would assume Twitch. You will need to specify the site name, track using a full profile URL, or set the default for the channel using the [/usetracker](https://github.com/kabiiQ/FBK/wiki/Configuration#overriding-the-default-website-for-track-with-the-tracker-command) command.

The Twitter tracker is a feature that, when enabled, allows users to track any Twitter feed and share updates in the server.

# User Commands

> 🔒 By default, channel moderators (Manage Messages permission) can track Twitter feeds. Tracking can be enabled for all users by running `/feature restricted Disabled`. You may want to disable the other tracker types (anime, streams) using the `/feature` command for this use-case.

The `/track` command can be used to track a Twitter feed. 

| Command | Description
| ---     | ---   
| /track | Track a Twitter feed in the current channel. Include the @ to make sure Twitter is used instead of another site. `/track @irys_en`<br />Alternatively, select Twitter as the `site` option in Discord. <br /> Alternatively, specify it manually: `/track twitter:irys_en`
| /untrack | Untrack a Twitter feed in the current channel. 

# Twitter Feed Notification Configuration

Configuration for the Twitter tracker is accessible through the `twitter` command. This command works the same as other [[Configuration Commands]]. For example, `/twitter setup` will provide an interactive embed for configuration.

> 🔒 Modifying the Twitter tracker only affects the **current channel** and thus requires the `Manage Channel` permission.

> 🙈 If you want to display the contents of Tweets marked as NSFW/'potentially sensitive', you must mark the channel NSFW in its channel settings within Discord.

These settings are all of type `toggle` and allow you to adjust the content included in the notification message when a Twitter feed is updated.

| Property Name | Description | Default Value
| ---           | ---         | ---
| tweets | If enabled, an update will be posted when tracked Twitter feeds post a `normal Tweet`. | `Enabled`
| quote | If enabled, an update will be posted when tracked Twitter feeds `quote tweet` other users. | `Enabled`
| reply | If enabled, an update will be posted when tracked Twitter feeds post a `reply` to a Tweet. | `Disabled`
| rt | If enabled, an update will be posted when tracked Twitter feeds retweet other users. | `Disabled`
| mediaOnly | if enabled, ONLY Tweets containing media will be posted. Text-only Tweets will be dropped completely. This applies to all Tweets automatically posted in the current channel, including re-tweets. | `Disabled`
| translate | If enabled, a translation will be automatically requested for Tweets posted by the bot. This feature may be restricted in the future. | `Disabled`

# Twitter Relay Speed

Currently new Twitter feeds are added to the high-priority "streaming" service (fast as possible Twitter updates) semi-manually. When I refresh the lists, all tracked Twitter feeds are added to this service. If you track a feed and want immediate updates, I can be reached in the bot discord or through DM if needed if you want me to refresh this list immediately. This should be automated eventually, but will require work to create a solution, and for now it's not super common that users track high priority feeds.

Newly tracked feeds (feeds that are not tracked in ANY server) may receive signifigantly slower updates until added to the list. 


# 🔔 Pinging a Role for Tweet activity with `/setmention`

To have a role mentioned when an account sends a new Tweet, you can use `/setmention`. 


Example: `setmention username:@ninomaeinanis role:@Tweet Alerts`

## Changing which Tweets will ping with `/twitterping config`

By default, if a role ping is configured, any Tweets (including quote and replies, but NOT retweets), will ping the assigned role. This can be changed using `/twitterping config`. 

(Advanced) If you have the same feed tracked in two channels (and a role is configured to be pinged) in the same server and want to simply disable all pings in one of the channels, you can use `/twitterping pings Disabled`. 

The role must already exist. This allows you to use an existing role in your server or create a new one for this purpose before running this command.

The currently configured role/text can be checked using the `/getmention` command.


# Twitter Spaces 

For notifications when Twitter Spaces from specific users are live, the livestream tracker module is used instead. More information is available on the [Livestream Tracker](https://github.com/kabiiQ/FBK/wiki/Livestream-Tracker) page, but the basic command is: `/track username:username site:Twitter Spaces`.

This is seperated to allow use of other 'stream' features, such as `/setmention` to ping specifically for Spaces being live, as well as to allow channel renaming during live events.

# Quick Setup

![](https://i.imgur.com/i87bhFE.png)
![](https://i.imgur.com/4SmP6hH.png)