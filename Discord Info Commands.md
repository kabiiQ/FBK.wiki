# ❓ FBK Wiki Link

The `help` command provides a link to this wiki. 

# 🕑 Get the timestamp for any Discord ID (snowflake)

All Discord objects (users, channels, roles, servers...) have a unique ID (called a [snowflake](https://discordapp.com/developers/docs/reference#snowflakes)) that both serves as the object's identity and contains information such as the time the object was created.

You can right click most objects in the client and if you are in Developer Mode, you will have an option to copy the ID. Putting that ID into the `timestamp` command will provide the exact time that object was created. This allows you to find when:
- A user first made their account
- A server role was created
- A channel was created
- A server was created
- A message was sent

Usage: `timestamp <id>`


# ℹ️ User Info Commands

## User info summary (server join time)
Usage: `jointime <username, mention, or user ID>`

If a target `user` is not provided, the bot will look display your account's join time.

Examples:
`jointime` to get your own join time for the current server.
`jointime kabii` to get the join time for `kabii` in the current server.

## Get user avatar

Usage: `avatar <username, mention, or user ID>` 

`user` is optional, if it is not provided your own avatar will be retrieved. 

Examples:

- `avatar` to get your own avatar.
- `avatar kabii` to get the avatar for `kabii` (must be in current server)
- `avatar 83452231084412928` to the avatar for `kabii` (can be any user ID anywhere on Discord)

## Get a user's Discord ID

Usage: `id <username>`

Looks up a user's Discord ID by username. User IDs can be more quickly found using Discord's "Copy ID" function. 


# 🏢 Server Info Commands

## Get server icon

Gets the server icon/avatar for the current server.

Usage: `icon`

## Get server info

Gets information about the current Discord server.

- Creation date
- Server owner
- Server ID
- Current member/channel/emoji count
- Voice region
- Basic Nitro boost stats

Usage: `server`

## Get all IDs in a server

The `ids` command will provide you with a file containing a list of all **role**, **channel**, and **user** ids from your server.

Command usage: `ids`
