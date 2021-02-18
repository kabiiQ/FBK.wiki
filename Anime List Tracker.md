# 📺 Anime List Tracker

> 🛑 **This feature needs to be enabled per-channel** 🛑
> 
> To enable the anime list tracker in the current channel, a channel moderator can simply execute the command **feature anime enable**. To learn more about changing the bot's configurations check out Configuration Commands. 
>
> If the bot does not have permissions to send messages in a tracker channel, the feature will be automatically disabled and can be manually re-enabled.

> ❗️ **Warning on overloading channel features**
> 
> If multiple trackers are used, it is recommended to keep them enabled in seperate channels. If enabled in a single channel, the bot will not be able to always guess the site you are trying to track. In this case, you will need to specify the site name, track using a full profile URL, or use the [usetracker](https://github.com/kabiiQ/FBK/wiki/Configuration#overriding-the-default-website-for-track-with-the-usetracker-command) command.

The anime list tracker is a feature that, when enabled, allows users to track their anime/manga list located on a supported website and share updates with their friends in the server. 

#### ⚙️ Currently supported websites: 
MyAnimeList.net
<br />Kitsu.io (?)
<br />anilist.co

# Commands

> 🔓 Once the feature is enabled in a channel, the track command is automatically unlocked so that any user can track their list in the channel. You can limit the users who have access by restricting the `Send Messages` permission to the anime list channel, or by running `feature lock enable`

<hr />

## Tracking an anime/manga list

The `track` command is used to track your anime or manga list in a channel. 

It is intended to only track your own list, as it will be associated with your username.

**Usage**: `track (site name) <username>`

If only the `anime` channel feature is enabled, the bot will assume the site name to be `mal` (MyAnimeList). If multiple trackers are enabled or you wish to use the `kitsu` target for your anime list, you will need to specify the site name. 

| Example Usages
| ---
| `track myusername`
| `track mal myusername`
| `track anilist myusername` (to target kitsu.io)
| `track https://myanimelist.net/animelist/myusername`
| `track https://anilist.co/user/myusername`


## Quick Setup Example

![](https://i.imgur.com/V4AjT5T.png)

<hr />

## Untracking an anime/manga list

The `untrack` command is used to untrack your anime or manga list. 

Usage: `untrack (site name) <username>`

General usage is same as the `track` command.

# Configuration

Configuration for the anime list tracker is accessible through the **listtracker** command. This command works the same as other Configuration commands. For example, **listtracker list** will view the current settings without editing. 

> 🔓 Modifying the anime list tracker configuration only affects the **current channel**, and requires the `Manage Channel` permission.

These settings are all of type `toggle` and allow you to adjust which types of list updates will trigger a message to be sent in the channel.


| Property Name | Description | Default Value
| ---           | ---         | ---
| new | If enabled, an update will be posted when users add a **new** anime/manga to their tracked list. | `enabled`
| status | If enabled, an update will be posted when users **change the status** of an anime/manga on their tracked list. For example, when a show is moved from **Plan to Watch** to **Watching**, or from **Watching** to **Dropped**. | `enabled` 
| watched | If enabled, an update will be posted when a user updates an anime/manga on a tracked list. For example, when the user gives the item a score or watches an episode. | `enabled`


# MyAnimeList Update Example

![](https://i.imgur.com/na5W5Ta.png)

# Listing Tracked anime lists with `tracked`

The `tracked` command will list all ;track'ed targets (yt, twitch, myanimelist).