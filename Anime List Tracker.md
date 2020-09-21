# 📺 Anime List Tracker

> 🛑 **This feature needs to be enabled per-channel** 🛑
> 
> To enable the anime list tracker in the current channel, a channel moderator can simply execute the command **feature anime enable**. To learn more about changing the bot's configurations check out Configuration Commands. 

> ❗️ **Warning on overloading channel features**
> 
> If multiple trackers are used, it is recommended to keep them enabled in seperate channels. If enabled in a single channel, the bot will not guess the website your user wishes to track and they must specify it. For example, if only the `anime` tracker is enabled in a channel, then `track kabii` will look for a `MyAnimeList` profile. If the `anime` **and** `livestream` trackers are enabled in a single channel, then `track kabii` will error and `track mal kabiiTV` or `track https://myanimelist.net/animelist/kabii` will need to be used. 

The anime list tracker is a feature that, when enabled, allows users to track their anime/manga list located on a supported website and share updates with their friends in the server. 

#### ⚙️ Currently supported websites: 
MyAnimeList.net
<br />Kitsu.io (?)
#### ⚙️Planned support for:
anilist.co

# Commands

> 🔓 Once the feature is enabled in a channel, any user can track their list in the channel. You can limit the users who have access by creating a channel for anime lists and restricting the `Send Messages` Discord permission.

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
| `track kitsu myusername` (to target kitsu.io)
| `track https://myanimelist.net/animelist/myusername`
| `track https://kitsu.io/users/myusername`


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