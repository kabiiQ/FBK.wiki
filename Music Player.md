# Music Player 🔈 

> 🛑 **This feature needs to be enabled per-channel** 🛑
> 
> To enable music commands in the current channel, a channel moderator can simply execute the command **feature music enable**. To learn more about changing the bot's configurations check out [[Configuration Commands]]. 

## Required Permissions

Anyone can add audio to queue. Since music commands must be manually allowed in a channel, you can limit the users who have access by creating a channel for music commands and restricting the **Send Messages** Discord permission.  

## For Server Moderators: Enabling the Music Bot

![](https://i.imgur.com/xX4A0SF.png)

## Basic `play` Command

![](https://i.imgur.com/WoN4eKS.png)

# Commands
> 🔐 Note on required permissions: `*` indicates you must be in a voice channel with the bot to use the command.
> 
> The `Manage Messages` permission is only checked in the specific channel where commands are executed, to allow for more flexibility in permissions. Most restricted music commands are based around this permission as users with it are considered _Moderators_ of the channel.
## Playing Audio
| Command | Permissions Required | Description | Usage Example 
| ---     | ---                  | ---         | ---   
| play | `None`* | Add a song or audio clip to the queue. You can provide a direct link to any supported source, a YouTube ID, or a YouTube search query.<br /><br /> If there is a file attached to the command message, the bot will play that file directly. <br /><br /> FBK will try to automatically join your voice channel if she is not in use. | `play https://www.youtube.com/watch?v=dQw4w9WgXcQ` <br /> `play dQw4w9WgXcQ` <br /> `play never gonna give you up` <br /> <br /> `play https://soundcloud.com/rick-astley-official/never-gonna-give-you-up`
| search | `None`* | Searches for a track by name, displaying the top results and allowing you to select the correct track to play without leaving Discord. To search SoundCloud, specify `sc` as the source. If no valid source is specified in the command (or if the `yt` source is used), **YouTube** will be searched. | `search never gonna give you up` <br /> `search sc never gonna give you up`
| playlist | `None`* | Add all tracks from a YouTube or other supported playlist to the queue. 
| replay | `None`* | Add the currently playing track to the end of the queue. | `replay`
| fplay | `Manage Messages` | Immediately start playing a track, interrupting anything currently playing. If a track was interrupted, it will be resumed afterwards. | `fplay dQw4w9WgXcQ`
| playnext | `Manage Messages` | Add a track to the front of the queue ("skipping in line") to be played next. | `playnext dQw4w9WgXcQ`

## Playback Manipulation

> 🔐 The permission required to manipulate the current track is linked to the user's ability to `fskip` a track. By default this means users will have this **permission for these commands only on tracks they queued**, or if they have the `Manage Messages` permission. You can think of this as users having "DJ" control over only their own tracks. You can allow all users to manipulate playback using the **musicbot restrictseek false** command. 

> 🕑 Commands involving timestamps or a time duration use the same standard ***time format***. 
 
| Command | Description | Usage Example 
| ---     | ---         | ---   
| seek | Skip directly to a specific time in the current track. | `seek 2m` <br /> `seek 2:10` <br /> `seek 2m10s` <br /> `seek 1h4m`
| ff | Skip forwards in the current track (fast-forward). <br /> If no time is provided, `10 seconds` will be used. | `ff` <br /> `ff 25` <br /> `ff 1:30` <br /> `ff 10m39s`
| back | Skip backwards in the current track (rewind). <br /> If no time is provided, `10 seconds` will be used. | `back` <br /> `back 25` <br /> `back 1:30` <br /> `back 10m39s`
| sample | Play the current track for a specified amount of time and then skip it. Useful for videos which undesirably loop. `sample 2m` will play **2 more minutes of audio** from the current track. | `sample` <br /> `sample 25` <br /> `sample 1:30` <br /> `sample 10m39s` <br />
| sampleto | Similar to `sample`, this time only plays the current track until a specific timestamp. ``sampleto 2m`` will play the current track **until it reaches 2:00**. | `sampleto 2m` <br /> `sampleto 1:45`

## Audio Manipulation/Filters

> 🔓 By default, all users can use these audio filter commands. To limit usage of these to the track "DJ" and channel moderators, you can use the **musicbot restrictfilters true** command.

| Command | Description | Usage Example
| ---     | ---         | ---
| volume | Set the volume for the current track. See the `volume` [configuration setting](https://github.com/kabiiQ/FBK/wiki/Music-Player#behavior) to change the default volume when a track starts. | `volume 25`
| speed | Manipulate this track's playback speed anywhere between 10% and 300% of the original speed. Specify as either a percentage (between 10 and 300) or as a decimal (between .1 and 3). `speed 1` or `speed 100` are equivalent commands that return the playback to normal 100% speed. | `speed 1.5` or `speed 150`
| pitch | Manipulate this track's pitch anywhere between 10% and 200% of the original. Specify as either a percentage (between 10 and 200) or as a decimal (between .1 and 2) | `pitch 1.5` or `pitch 150`
| bass | Apply a bass boost to this track. Specify the boost as a percentage or decimal between 0 and 100% maximum supported boost. `bass 0` removes the boost. | `bass 100` or `bass 1`
| dt | Applies a preset equivalent to `speed 125`. (This matches the speed songs are heard when using the double time ["DT"] mod in osu!) | `dt`
| nc | Applies a preset equivalent to `speed 125` + `pitch 125`. (This matches how songs are heard when using the nightcore ["NC"] mod in osu!) | `nc`
| rotate | Applies a 3d audio effect where the audio rotates 'around' the listener. Note that not all clients receive stereo audio from Discord, such as Android. The rotation effect can be sped up by specifying a speed, the default is `.25`. | `rotate` or `rotate .25`
| karaoke | (EXPERIMENTAL) | `karaoke`
| reset | Removes all active filters except volume to return audio to normal. | `reset`


## Queue Information
| Command | Permissions Required | Description | Usage Example 
| ---     | ---                  | ---         | ---   
| np | `None` | View the currently playing audio track. | `np`
| queue | `None` | View the entire* current audio queue. *If information on specific tracks in queue is needed beyond the number FBK can list in a Discord message, you can specify the track to start listing from. | `queue` <br /> `queue 10` 

## Queue Manipulation
| Command | Permissions Required | Description | Usage Example 
| ---     | ---                  | ---         | ---   
| skip | `None`* | Vote to skip the currently playing audio track. By default, command will always `fskip` when the user has permission over the current track. | `skip`
| fskip | `Manage Messages` <br />(or `track owner`) | Instantly skip the currently playing audio track. | `fskip`
| remove<br /> clear | `fskip` permissions <br /> on selected tracks | Remove tracks from the queue by their position in queue or by their user. Accepts (both open and closed) ranges to remove multiple tracks from queue at once. | `remove 1` <br /> `remove 1-4` <br /> `remove 3-` (removes all tracks in and after position 3) <br /> `remove -3` (removes all tracks before and including position 3) <br /> `remove -`, `remove all`, or `clear` (removes all tracks in queue) 
| pause | `None` | Pause audio playback indefinitely. | `pause`
| resume | `None` | Resume audio playback if paused. | `resume` 
| shuffle | `Manage Messages` | Shuffle (randomly re-order) the tracks currently in queue. | `shuffle`
| loop | `Manage Messages` | Toggles queue repeating/looping. When enabled, tracks are re-added to the end of the queue when they end. | `loop`
| stop | `None`* | Combines `clear` and `fskip`. Skips all tracks in queue (for which you have permission), including the current track. 

# Configuration
Music specific configuration is generally accessible though the **musicbot** command. This command works the same as other Configuration commands. For example, **musicbot list** to view current settings without editing.

> 🔐 Modifying music bot settings affects the entire guild and requires `Manage Channels` permission.

## Settings available in **musicbot**

## Cleanup
| Property Name | Description | Type | Default Value
| ---           | ---         | ---  | ---  
| `clean` | Deletes relevant Now Playing notifications for a song when it stops playing. | `toggle` | `enabled`
| `cleanuser` | Additionally deletes the user's command message. <br /> Requires the **bot** to have `Manage Messages` permissions in the command channel to delete other user messages. | `toggle` | `disabled`


## Permission
| Property Name | Description | Type | Default Value
| ---           | ---         | ---  | ---  
| `maxtracks` | The maximum number of tracks allowed in queue from a single user. `0` represents no track limit. | `number` | `0`
| `ownerperms` | Gives the song owner (the person who queued a track) permission over that track. ❗️❗️ | `toggle` | `enabled`
| `restrictfilters` | Restricts the usage of [audio filters](https://github.com/kabiiQ/FBK/wiki/Music-Player#audio-manipulationfilters) commands to the track "DJ" (the person who queued the track) and channel moderators. This is disabled by default, so all users can use these commands. | `toggle` | `disabled`
| `restrictseek` | Restricts the usage of [playback manipulation](https://github.com/kabiiQ/FBK/wiki/Music-Player#playback-manipulation) commands to the tracj "DJ" (the person who queued the track) and channel moderators. If disabled, all users can use these commands. This is enabled by default to prevent abuse (for example, fast-forwarding to the end of a track to skip it), but you are free to disable it. | `toggle` | `enabled`

>  ❗️❗️ The `ownerperms` setting is `enabled` by default. This allows the user who queued a track to instantly skip the track as well as change its playback filters (speed, pitch). They become the "DJ" of this track. This is **not recommended** to be disabled unless you have a specific need for restricting bot control. 

## Behavior
| Property Name | Description | Type | Default Value
| ---           | ---         | ---  | ---  
| `volume` | Changes the default volume for all tracks played in this server. | `number` | `15`
| `alwaysfskip` | Changes the **skip** command to always instantly skip the current song if the user is allowed to use **fskip**. This reduces flexibility but simplifies skipping to one command, **skip**. | `toggle` | `enabled`
| `skipIfAbsent` | Skips a song if it begins to play and the owner (the person who queued the track) is no longer in the bot's voice channel. | `toggle` | `disabled`
| `ratio` | Sets the percentage of users in the voice channel voting to skip a song that will instantly trigger a skip. The song will be skipped when either the user `ratio` or user `count` is met, whichever happens first. | `number` | `50`, representing 50% of the voice channel.
| `count` | Sets the number of users in the voice channel voting to skip a song that will instantly trigger a skip. The song will be skipped when either the user `ratio` or user `count` is met, whichever happens first. | `number` | `4`
| `limit` | Sets the absolute maximum volume that can be set by server admins within the `volume` command. | `number` | `200`