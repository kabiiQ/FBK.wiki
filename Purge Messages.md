# 🧹 Message Purge Commands

> 🔒 Using purge commands to delete messages in a channel requires you to have the `Manage Messages` permission in that channel. 

**Purge** commands allow you to quickly delete multiple messages from a channel.

Restrictions:
1) Purge commands will skip deleting pinned messages. 
2) Due to Discord limitations, messages more than [14 days old](https://github.com/discord/discord-api-docs/issues/208) can not be bulk-deleted. 

# Purging by specifying the number of messages to delete (`purge`)

The `purge` command is used to specify the number of recent messages to delete. 

Usage: `purge <# of recent messages to delete`

Example: `purge 20` to delete the **last 20 messages** in the channel.

## Usage Example

![](https://i.imgur.com/bvm6ZGJ.png)

# Purging by specifying the **first** message ID to delete (`purgefrom`)

If you want to remove recent chat history up to a particular message, it is easier to grab the [message ID](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) and use the `purgefrom` command, ***rather than counting how many messages to delete.*** 

Usage: `purgefrom <message ID>`

> ❗ This will delete all messages **between and including this message ID and the most recent message in the channel**.

See the [Discord article on getting message IDs](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) for enabling developer mode to access message IDs.

![](https://i.imgur.com/vU57T59.png)

![](https://i.imgur.com/yJHt4Rl.png)

![](https://i.imgur.com/KYezfFh.png)

# Purging by specifying the **first and last** messages to delete (`purgebetween`)

Similar to `purgefrom`, you will need to specify [Discord message IDs](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) to purge messages using the `purgebetween` command. 

Usage: `purgebetween <first message ID> <last message ID>`

> ❗ This will delete all messages **between and including the two messages specified.**

![](https://i.imgur.com/j3aGQZI.png)

![](https://i.imgur.com/J2W58Y6.png)
 
# 🔍 Specifying specific users to purge

`purge`, `purgefrom`, and `purgebetween` are additionally able to target specific users instead of deleting all messages.

To target users, you will need to retrieve and provide their [Discord user IDs](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) at the end of the command.  

Example: `purge 20 83452231084412928` will check the last 20 messages in the channel and delete those from user `83452231084412928`. 