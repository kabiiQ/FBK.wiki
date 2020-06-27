# 🔨 Moderation Utility Commands

#### FBK does not have a focus on server moderation commands, but some utility commands are available. 

# Mass Drag Users in Voice Channels

## Dragging all users from one channel into another

> 🔐 Requires the `Move Members` permission.

Command: `drag`

Using the `drag` command prepares the bot to move the users in her channel. Once `drag` is executed, the next time the bot is moved she will bring all the users in her current channel along with her. 

## Dragging all users in the server into your voice channel

> 🔐 Requires the `Manage Channels` permission.

Command usage: `drag all`

# Randomizing a Role's Color

> 🔐 Requires the `Manage Role` permission.

If you would like some help picking a new color for a role, see `randomcolor`!

Command usage: `randomcolor <role name>`

# Generic Moderation Commands

##  Kick or Ban by User ID

Again, these commands are not intended for taking over moderation functionality for a server.

However, you may find the `ban` command useful for adding a ban for any user's ID, **even if they are not in the server.**

### Commands
 
`kick <user ID>` <br />
`ban <user ID>` <br />
`unban <user ID>` <br />
`slowmode <time in seconds>`

# Removing Empty/Unused Roles

> 🔐 Requires the `Manage Roles` permission.

The `cleanroles` helps to find and remove roles which do not have any members. 

You will be asked to confirm before the roles are deleted.

Usage: `cleanroles`
