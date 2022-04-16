# 🧹 Message Purge Commands 

> 🔒 Using purge commands to delete messages in a channel requires you to have the `Manage Messages` permission in that channel. 

**Purge** commands allow you to quickly delete multiple messages from a channel.

Restrictions:
1) Purge commands will skip deleting pinned messages. 
2) Due to Discord limitations, messages more than [14 days old](https://github.com/discord/discord-api-docs/issues/208) can not be bulk-deleted. 

# Purging by specifying the number of messages to delete '

The `/purge count` command is used to delete a specific number of recent messages.

Example: `/purge count number:20` to delete the **last 20 messages** in the channel.

## Usage Example

![](https://i.imgur.com/XNyfVCY.png)

# Purging by specifying the first message ID to delete 

If you want to remove recent chat history up to a particular message, it is easier to grab the [message ID](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) and use the `/purge from` command, ***rather than counting how many messages to delete.*** 

Usage: `/purge from <start>`

> ❗ This will delete all messages **between and including this message ID and the most recent message in the channel**.

See the [Discord article on getting message IDs](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) for enabling developer mode to access message IDs.

![](https://i.imgur.com/vU57T59.png)

![](https://i.imgur.com/m1WjrNz.png)

![](https://i.imgur.com/FECx0Ni.png)
