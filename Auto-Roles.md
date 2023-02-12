 # 🛠 `Autorole` Setup

Autoroles are rules which can be set up to automatically assign users certain roles in your server when they perform certain actions. 

All autorole commands follow the basic command format of `/autorole <trigger type> <create/remove/list> <parameters>`. 

> 🔐 Modifying a server's autorole rules requires you to have the `Manage Roles` permission in that server.

#### ⚙️ Currently supported triggers: 
    - Users selecting roles with Buttons
    - Users joining your server
    - Users joining/leaving a voice channel
    - Users reacting to a specific message


# Assigning a Role Automatically Using Buttons

Users can be allowed to select roles in a server using Buttons. Buttons are a relatively new Discord feature and are good to replace "reaction" role assignment entirely.

They can be used similarly to reaction roles, and there is a command to convert directly from exisitng FBK reaction roles.

With buttons, the bot must send the message that the buttons will be added to. However, you are still able to edit this message later using commands.

# **Tasks**

## Creating a new "button role" (bot) message



## Adding a role to a "button role" message

## Removing a role from a "button role" message

## Editing the content of an existing "button role" message

## Deleting a "button role" message entirely

## Creating a "button role" message from an FBK reaction role message

# Assigning a Role to Users Joining your Server

A role can be automatically assigned to users joining your server. You can configure this to only give the role to users joining with a specific invite*, or to any user joining the server.

> ❓ For this type of rule, you will specify the role to be used, to integrate this feature into your existing permissions setup.

# **Tasks** 

## Adding a role assigned to all users who join the server

Command: `/autorole join create <ROLE>`

<hr />

## Adding a role assigned to users who join the server with a specific invite code

> ❗️ Discord does not provide exact data on the invite code a user used to join a server. If you are using the autorole feature for **specific invite codes**, FBK will assume which code was used by viewing the invite code "usage", but FBK and in fact **no Discord bot** can guarantee 100% which invite code was used. <br /> <br /> I have not seen this feature return an incorrect invite code, but if users are rapidly joining the server, this information may be delayed by Discord. If FBK can not safely assume which code was used, the autorole rule will be ignored, and only autoroles configured for "all" users will be assigned. <br /> <br /> Unfortunately then, you should not attempt to create an invite that assigns "moderator" perms with this or **any Discord bot**, however seperate roles for your "Twitch" and "YouTube" invites would be safe. 

Command: `/autorole join create <ROLE> <INVITE>`

Example: `/autorole join create [@Twitch Viewer] [ucVhtnh]`

## Example 

Role must already exist on server: 

![](https://i.imgur.com/I9fQ9KH.png)

<hr />


## Removing an existing autorole rule

You can remove an existing autorole by using an identical command to creation, but with the `remove` target instead of `create`.

Command: `/autorole join remove <ROLE> (INVITE)`

<hr />


## Listing existing join autorole rules

Command: `/autorole join list`

# Assigning a Role to Users in a Voice Channel

A role can automatically be assigned to users who are in a voice channel, and removed when they leave the channel. This can be configured to only give the role to user's joining a specific voice channel, or to give a general role to users in any voice channel.

For a common use case, this can be combined with basic Discord permissions to create text channels only visible for people in voice chat.

> ❓ For type of autorole, the bot will create a role when an autorole rule is created. You can then rename or recolor this role as you wish.

# **Tasks**

## Adding a role assigned to users joining **any** voice channel

Command usage: `/autorole voice create`

### Removing the role that is assigned when joining **any** voice channel: 

Command usage: `/autorole voice delete`


## Example

![](https://i.imgur.com/euzfDLg.png)

<hr />

## Adding a role assigned to users joining a **specific** voice channel

Command: `/autorole voice create <channel=VOICE CHANNEL>`

### Removing the role that is assigned when joining a specific voice channel:

Example: `/autorole voice delete [channel=#Voice]`

## Listing existing voice autorole rules

Command: `/autorole voice list`

<hr />

# Assigning a Role to Users Reacting to a Specific Message

# NOT RECOMMENDED. USE BUTTON ROLES

## It is recommended to use **Button Roles** (at the top of this page) instead of reaction roles. Reactions were not originally intended for this use, and we finally have a proper alternative.
<br />

A role can automatically be assigned to users reacting to a specific pre-configured message.

# **Tasks**

> ❗️ This type of autorole will require you to find a message's ID. You can use Discord's Developer Mode to find the ID of any Discord object, including messages. See the [Discord help article](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) on retrieving Discord user IDs.

> ❓ For this type of autorole, you will specify both an existing message and an existing role to be used. This allows you to set up the message content and layout in the way that best fits your server.

This type of autorole allows you to set up a message that will allow users to add or remove a specific role from themselves using reactions. 

When an autorole rule is created, the bot will add the reaction of your choice to the specified message. Users can add/remove a reaction at any time to toggle their assignment to this single role. 

> 🙂 You can select the autorole's emoji from any basic emoji supported by Discord, or from custom server emotes. When using custom server emotes, the bot **must be in the server the emote is from.** As such, it is recommended to use only emotes from your own server.

## Activating a reaction role message

Command: `/autorole reaction add <MESSAGE ID> <EMOJI> <ROLE>`

Command example: `/autorole reaction add [message=680668971833491470] [emoji=❤️] [role=@Twitch Notifications]`

## Example:

![](https://i.imgur.com/sWf5VTE.png)

<hr />

## Deactivating a reaction role message

Command:  `/autorole reaction remove <MESSAGE ID> (EMOJI)` 

If the emoji is specified, only that specific emoji's reaction-role will be removed.

Example: `autorole reaction remove [message=680668971833491470] [emoji=❤️]`

If the emoji is not specified, all reaction roles will be removed from this message.

Example: `/autorole reaction remove [message=680668971833491470]`

<hr />

## Listing existing reaction role messages

Command: `/autorole reaction list`

## Resetting the reaction counts 

Manual emote count reset: `/autorole reaction reset`

If there are too many reactions on a single message (this is several thousand), Discord may stop consistently sending enough reactions to make the channel work for reaction-roles. `/autorole reaction reset` can be used to reset the reaction counts for this channel back to 0 to work around this.

Another option is to run `/cleanreactionscfg clean Enabled` to automatically remove user reactions after they use the channel. This is not the default behavior as it is less user-friendly. Users going to the channel will not be able to see which reaction-roles they previously selected. 