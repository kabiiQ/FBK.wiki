# Music Player 🔈 

> 🛑 **This feature needs to be enabled per-channel** 🛑
> 
> To enable music commands in the current channel, a channel moderator can simply execute the command **/feature music Enabled**. To learn more about changing the bot's configurations check out [[Configuration Commands]]. 

This can be copied directly into Discord: `/feature music value:Enabled`

## Required Permissions

Anyone can add audio to queue once the feature is enabled. Since music commands must be manually allowed in a channel, you can limit the users who have access by creating a channel for music commands and restricting the **Send Messages** Discord permission.  

## For Server Moderators: Enabling the Music Bot

![](https://i.imgur.com/niy7R2P.png)

## Basic `play` Command Usage

![](https://i.imgur.com/YCinvL2.png)

# Commands

## Playing Music with the `/play` Command

> 🔐 Options with `*` are required for the command.
> Options with `+` require the `Manage Messages` permission in the channel.
> Note on required permissions: you must also be in a voice channel with the bot to use the command.


### - `/play` is the primary command for adding music to the queue.

| Command Option | Description
| ---            | ---   
| song(*) | You can provide a direct link to any supported source, a YouTube video ID, or text to be searched on YouTube.
| attachment | Set this option to play an **attached file** instead of searching for the `song` specified.
| playlist | Set to True to add ALL tracks to the queue from a YouTube or other supported playlist link. 
| forceplay(+) | Set to True to immediately start playing a track, interrupting anything currently playing. If a track was interrupted, it will be resumed afterwards.
| playnext(+) | Set to True to add this track to the front of the queue ("skipping the line") to be played next, instead of to the end of the queue.

### - `/search` can be used to search for a track by name, displaying the top results and allowing you to select the correct track within Discord.

## Skipping Tracks in Queue with `/skip` 

`/skip` will begin a vote-skip for the current track.

By default, the track will be instantly skipped (without any need to vote-skip) if you were the user who queued it, or if you are a channel moderator.

Admins can configure how many /skips (as a percentage of users in the voice channel) are needed, see [[Music-Player#configuration-using-musiccfg]].

## Playback Manipulation

> 🔐 By default users have **permission for these commands only on tracks they queued**, or if they have the `Manage Messages` permission. You can think of this as users having "DJ" control over only their own tracks. You can instead allow all users to manipulate playback using the **/musiccfg restrictseek False** command. 

> 🕑 Commands involving timestamps or a time duration use the same standard ***time format***. For example:
> `2m` for 2 minutes
> `2:10` for 2 minutes + 10 seconds
> `2m10s` for 2 minutes + 10 seconds
> `1h4m` for 1 hour + 4 minutes

### - Skipping Through Music

| Command | Description 
| ---     | ---        
| /seek time | Skip directly to a specific time in the current track.
| /seek forward | Skip forwards in the current track (fast-forward). <br /> If no time is provided, `30 seconds` will be used.
| /seek backward | Skip backwards in the current track (rewind). <br /> If no time is provided, `30 seconds` will be used.
| /music sample | Play the current track for a specified amount of time and then skip it. Useful for videos which undesirably loop. `/music sample 2m` would play **2 more minutes of audio** from the current track.
| /music sampleto | Similar to `/music sample`, but only plays the current track until a specific timestamp. `/music sampleto 2m` would play the current track **until it reaches 2:00**.

## Audio Manipulation/Filters

> 🔓  All users can currently use the audio filter commands. 
> 🔐 To allow all users to use the "volume" command on other user's tracks, use `/musiccfg restrictfilters False`

### - Audio Manipulation with `/music`

| Command | Description
| ---     | ---
| /music volume | Set the volume for the current track.
| /music speed | Manipulate this track's playback speed anywhere 10% and 300% of the original speed. Specify the `percent`. `/music speed 200` would play a track twice as fast. `/music speed 100` or `/music reset` will return the playback to normal (100% speed).
| /music pitch | Manipulate this track's pitch anywhere between 10% and 200% of the original. Specify the `percent`.
| /music bass | Apply a bass boost to this track. Specify the percent of the `boost` from `0` (no boost) to `100` (maximum supported boost).
| /music rotate | Apply a 3D anudio effect where the audio rotates 'around' the listener. Note that not all clients receive stereo audio from Discord, including Android. The rotation effect can be sped up by specifying a `speed`, the default is .25.
| /music doubletime | Apply a filter equivalent to `/music speed 125`.
| /music nightcore | Apply a filter equivalent to `/music speed 125` + `/music pitch 125`
| /music daycore | Apply a filter equivalent to `/music speed 75` + `/music pitch 75`
| /music reset | Resets all active audio filters (not volume, or sample) to return audio to normal. 

## - Music Queue Information

| Command | Description
| ---     | ---
| /np | View the currently playing audio track.
| /queue list  | View all the tracks currently in queue to be played.
| /queue list `from` | If there are too many tracks in queue to display, you can specify the track to start listing from. 

## - Music Queue Manipulation

> 🔒 Commands with (+) require `Manage Messages` permission in the channel to use.

| Command | Description
| ---     | ---
| /stop | Remove all tracks waiting in queue, and skip the current track to end playback. Equivalent to `/music remove all` + `/skip`
| /queue remove tracks `numbers` | Remove tracks from the queue by their position in the queue. Accepts ranges to remove multiple tracks from queue at once, such as `/queue remove 1-5`.<br />You can only `remove` tracks that you otherwise have permission to skip.
| /queue remove user `user` | Remove tracks from the queue that were added by a specific user.<br />You can only `remove` tracks that you otherwise have permission to skip.
| /queue pause | Pause audio playback.
| /queue resume | Resume audio playback if paused.
| /queue replay | Re-add the currently playing audio track to the end of the queue.
| /queue loop(+) | Toggle queue repeating/looping. When enabled, tracks are re-added to the end of the queue after they finish playing.
| /queue shuffle(+) | Randomly re-order the audio tracks currently in queue.
| /queue clear | Remove all audio tracks currently waiting in queue. Does not skip the current track. Equivalent to `/music remove all`

# Configuration using `/musiccfg`
Music specific configuration is generally accessible though the `/musiccfg` command. This command works the same as other [[Configuration Commands]]. For example, **`/musiccfg setup`** will display an interactive embed in Discord for configuration.

> 🔐 Modifying music bot settings affects the entire guild and requires `Manage Channels` permission.

## Settings available in **musicbot**

### Cleanup
| Property Name | Description | Type | Default Value
| ---           | ---         | ---  | ---  
| `deleteold` | Deletes Now Playing notifications for a song after it stops playing. | `toggle` | `Enabled`

### Permission
| Property Name | Description | Type | Default Value
| ---           | ---         | ---  | ---  
| `maxtracks` | The maximum number of tracks allowed in queue from a single user. `0` represents no track limit. | `number` | `0`
| `ownerskip` | Gives the song owner (the person who queued a track) permission over that track. ❗️❗️ | `toggle` | `Enabled`
| `restrictfilters` | Restricts the usage of the `/music volume` command to the track "DJ" (the person who queued the track) and channel moderators. This is disabled by default, so all users can use this commands. | `toggle` | `Disabled`
| `restrictseek` | Restricts the usage of [playback manipulation](https://github.com/kabiiQ/FBK/wiki/Music-Player#playback-manipulation) commands to the track "DJ" (the person who queued the track) and channel moderators. If disabled, all users can use these commands. This is enabled by default to prevent abuse (for example, fast-forwarding to the end of a track to skip it), but you are free to disable it. | `toggle` | `Enabled`

>  ❗️❗️ The `ownerskip` setting is `Enabled` by default. This allows the user who queued a track to instantly skip the track as well as change its playback filters (speed, pitch). They become the "DJ" of this track. This is **not recommended** to be disabled unless you have a specific need for restricting bot control. 

### Behavior
| Property Name | Description | Type | Default Value
| ---           | ---         | ---  | ---  
| `initialVolume` | Changes the default volume for all tracks played in this server. | `number` | `15`
| `forceskip` | Changes the **skip** command to always instantly skip the current song if the user is the person who queued it or a channel moderator. If this is disabled, users will be forced to vote to skip their own tracks. | `toggle` | `Enabled`
| `skipIfAbsent` | Skips a song if it begins to play and the owner (the person who queued the track) is no longer in the bot's voice channel. | `toggle` | `Disabled`
| `skipRatio` | Sets the percentage of users in the voice channel voting to skip a song that will instantly trigger a skip. The song will be skipped when either the user `ratio` or user `count` is met, whichever happens first. | `number` | `50`, representing 50% of the voice channel.
| `skipCount` | Sets the number of users in the voice channel voting to skip a song that will instantly trigger a skip. The song will be skipped when either the user `ratio` or user `count` is met, whichever happens first. | `number` | `4`
| `volumeLimit` | Sets the absolute maximum volume that can be set by server admins within the `volume` command. | `number` | `200`