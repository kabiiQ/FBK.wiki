> ## After September 2026, please migrate to the FBK bot verified with Discord (FBK#9965). Some features are now longer functional on the legacy FBK instances after policy changes from Discord.

> ## The short version: use [this invite link](https://discord.com/oauth2/authorize?client_id=1113221032908693534&permissions=2269675756448848&scope=applications.commands%20bot) to add the verified bot and then run the `/transferdata` command. (!!) Ensure the new bot has sufficient permissions (!!) You can then remove the old bot.

# Migrating from legacy FBK instances 

- FBK#5779 / FBK #1 / White / The Original
- FBK#2816 / FBK #2 / Purple
- FBK#5536 / FBK #3 / Orange 
- FBK#3484 / FBK #4 / Maroon 
- FBK#0411 / FBK #5 / Red
- FBK#2487 / FBK #6 / Blue
- FBK#7203 / FBK #7 / Green

## History

FBK was originally split into instances, which could have been part of a larger project with different VTubers or personalities being represented. This did not happen and the 9th instance (FBK#9965) became the final, which was verified with Discord in 2023. 

## Starboard and Welcome Messages


A [recent policy change by Discord](https://support-dev.discord.com/hc/en-us/articles/40281523410967-Changes-to-Privileged-Intent-Access-for-Discord-Apps) has limited the legacy instances' access to some Discord data. 

The legacy instances are now obsolete as features have been limited and do not offer any additional functionality.

The following features are no longer functioning:

- Welcome Messages (working on verified instance)
  - Server join/leave logging 
- Starboard (pending approval, not currently functional anywhere)

**Restoring functionality will require migrating to the verified FBK bot instance.** I realize this is inconvenient, but there is not much to be done at this point. The verified FBK has been around since 2023, but a number of servers added the legacy instances before this. 

## Migrating Bot Instances

Migrating between FBK instances has already been possible and is fairly simple through a self-service command, `/transferdata`. 

### Transferring All Data

> The short version: use [this invite link](https://discord.com/oauth2/authorize?client_id=1113221032908693534&permissions=2269675756448848&scope=applications.commands%20bot) to add the verified bot and then run the `/transferdata` command. (!!) Ensure the new bot has sufficient permissions (!!) You can then remove the old bot.

If you are comfortable administrating a Discord server, you likely do not need to follow step by step. However, the full process is as follows:

1) [Invite the verified bot FBK#9965](https://discord.com/oauth2/authorize?client_id=1113221032908693534&permissions=2269675756448848&scope=applications.commands%20bot) to the server where you are currently using the legacy instance. You will need to keep both versions of the bot in the same server for a bit. Do not kick the old bot yet. 

2) Make sure the new bot has the same or more permissions. This is critically important, see the Permissions section below. 

3) Run `/transferdata` in your server. It does not matter which FBK instance the command is ran from.

4) Follow the embed instructions from the command to select the OLD bot and the NEW bot to transfer all data into.

5) After a successful transfer, you can remove the old bot from your server.

### Permissions

### THIS IS REALLY IMPORTANT PLEASE THERES SO MANY FAILED TRACKER MESSAGES COMING THROUGH

Make sure the new bot has the same or more permissions in your server/channels. For example, it must have permission to send messages in every channel you are using YT/Twitter trackers in. Transferring data will not check and prompt for the permission warnings that typically occur when using `/track`, so the trackers may simply fail to send notifications. 

Keep in mind if you use any more specific features like channel renaming for livestreams, the bot will require the permission to manage at least that Discord channel. Many features will disable themselves automatically if they encounter a denied permission, and may not be able to notify you. 

Hopefully you have a bot permission role that you can simply assign to the new bot, making the transfer very simple. If not, and you are one of the many servers who had a struggle even getting the bot to allow you to `/track` originally, you may want to just assign the Administrator permission. Even though this is not recommended for public servers, many servers do not have a clean permissions setup and have permissions denied manually in every channel, already relying on the Administrator permission for basic moderation access. 

The "view server as role" feature in Discord is very helpful for troubleshooting where the bot role can and can not view or send messages. Again, if you do not care and this is not for a large public server you may want to simply give the bot role Administrator. 

There is an [alternative Administrator invite link](https://discord.com/oauth2/authorize?client_id=1113221032908693534&permissions=8&scope=applications.commands%20bot) if this is desired, granting all permissions.

### Complications

All configurations transfer to the new bot.

There are some complications where the bot would normally edit its own messages, as Discord will not allow the new bot to edit the old bot's messages.

- Stream notifications that would get edited at the end of a stream will get stuck and the bot will abandon them. 

- Any button-based autorole messaages will need to be re-created by the new bot using `/autorole button repost` in any applicable channels. 