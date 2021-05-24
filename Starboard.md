# Starboard ⭐

A starboard is a channel in your Discord server where messages that receive enough "star" (⭐) emoji reactions will be placed. 

A starboard is usually used to highlight memorable moments or valuable content, in a way **similar** to pinned messages. A starboard is useful in allowing users in the server to "star" messages without any moderator interaction, and without worrying about the 50 pinned messages limit in Discord. 

Once a message is on the starboard, users can add stars to the post from either the original message or from the starboard post itself. 

By default, messages will be placed on this starboard when they reach `3` star (⭐) reactions. The required stars can be changed using the configuration described below.

By default, messages will be removed from the starboard if the all stars are removed from the message (either by users or if 'cleared' by a moderator), or if the original message is deleted. 

<hr />

## Starboard Demo

Obviously, you will typically not want to star messages in the starboard channel like this, this is purely for a demonstration. 

![](https://i.imgur.com/Xj2Uapr.png)

## Creating a starboard (`starboard here`)

You can set up a starboard for your server by using the `starboard here` command **in the channel** you would like you be the starboard.

Example usage: `starboard here` in your #starboard channel

<hr />

## Moving or removing the starboard 

The starboard channel can be changed by running `starboard here` again in a different channel. 

You can also run the `starboard disable` command to disable the starboard for your server.

<hr />

## Excluding channels from the starboard

If you need to exclude messages in specific channels in your server from being placed on the starboard (for example a moderator channel), this can be done through the `feature` command. 

You are **unlikely** to need to change this setting, as sensitive content should not be receiving the required number of 
stars regardless, but is provided for a unique use case.

To disable messages in a channel from being eligible for starboarding, use `feature starboarded disable`. 

<hr />

## Manually adding a message to the starboard (`starmessage`)

> ❓ You will need to use Discord message IDs for this command. See the [Discord help article](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) on retrieving IDs.

In some cases, especially if you have the minimum `stars` set to a higher value, you may want to add a message to the starboard immediately regardless of its star count. 

This can be done by server moderators (`Manage Messages` permission), using the `starmessage` command in the same channel as the target message.

Usage: `starmessage <`[message id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)`>`

<hr />

## Starboard configuration (`starboard`)

> 🌟 By default, messages will be placed on this starboard when they reach `3` star (⭐) reactions. The required stars can be changed quickly by using `starboard star <minimum star count>` for example, **`starboard star 10`** will place messages on the starboard when they reach `10` star reactions. 
>
> The emote can be changed from the star by changing the `emote` field. For example, **`starboard emote 🔥`** would make this board more of a "fireboard". 

Configuration for the starboard is accessible through the `starboard` command. This command works the same as other [[Configuration Commands]]. For example, **starboard list** will view the current settings without editing. 

To view an interactive embed within Discord to change starboard settings, simply run the `starboard` command in your server after you have created a starboard.

> 🔓 Modifying the starboard configuration affects the **server**, and requires the `Manage Channels` permission.

| Setting | Description | Type | Default Value
| ---  | ---         | ---  | ---
| channel | The Discord channel ID of the starboard channel. This can be manually changed here, but it is easier to use the `starboard here` command in your desired starboard channel. | `channel id` | The ID of the channel you used `starboard here` in
| stars | The minimum star reactions a post must receive to be placed on the starboard. | `number` (1+) | `3`
| removeOnClear | If enabled, a message will be removed from the starboard if its star reactions are cleared by a moderator. | `toggle` | `enabled`
| removeOnDelete | If enabled, a message will be removed from the starboard if the original message is deleted (by the user or by a moderator). | `toggle` | `enabled`
| mention | If enabled, users will be mentioned in the starboard channel message (@username) if their message is placed on the starboard. | `toggle` | `disabled`
| nsfw | If enabled, messages from channels marked as NSFW can be included on the starboard. | `toggle` | `disabled`
| emoji | The emoji that is used to vote for starboard posts. This can be changed from the default ⭐ to any standard emoji. <br /> Custom emotes (uploaded to the server) can also be used, but you must use one from the same server or ensure the bot is in the server with that emote, or the bot will not be able to post the emote.