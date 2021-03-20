# 👋 Automatic User Welcoming

The user welcoming feature (henceforth "welcomer") can be used to welcome users to your server in a more configurable/dramatic way than the default Discord messages.

# Enabling the Welcomer

Welcome messages are enabled as soon as you set up a channel that the messages will be sent to. This can be done quickly by running the command **welcome here** in the channel you want to be for welcoming users. It can also be set to a different channel by using **welcome channel #channel** but you must make sure the bot has permission to send messages in that channel. 

**welcome channel remove** will **disable** the welcomer and stop welcome messages from being posted.

# Welcome Message Configuration

Configuration for the Twitter tracker is accessible through the `welcome` command. This command works the same as other [[Configuration Commands]]. For example, `welcome list` will view the current settings without editing, and `welcome` on its own will provide an **interactive embed** to set up the tracker.

See the bottom of this wiki page for visual examples of welcomer configurations.

> 🔒 There is one welcome configuration for each Discord server and thus modifying it requires the `Manage Channels` permission.

## Options available in `welcome`

| Property Name | Description | Type | Default Value | Applies To 
| ---           | ---         | ---  | ---           | ---
| channel | The channel ID that messages will be set to.<br />To **disable the welcomer**, run the command **welcome channel remove** which will unset this property. | `text channel` | not set | all
| message | The message that will be sent as TEXT when a user joins the server. <br /><br />Plain-text allows this field to support **@mentioning** the user who has joined. **If you want to mention the user** joining your server, you must configure this field to include `&mention` somewhere.<br /><br />This field will always be included if it is configured. See below for the variables that can be inserted into this message. | `string` | not set | `TEXT`
| image | If this is set to a valid image, the welcomer will generate a custom welcome image for users joining the server. You can set this field to a direct image upload to Discord. | `image` | not set | `IMAGE`
| color | The color used for text on a generated welcome image.<br />You can find a color using any HEX [color picker](https://www.google.com/search?q=color+picker) online or use the one in Discord. | `color` | `#FFFFFF` (white) | `IMAGE`
| tagline | A (very short) message that will be prominent in the welcome image/embed. This is not used if neither an image or embed is enabled. | `string` | WELCOME | `IMAGE|EMBED`
| text | Additional text which will be placed on the bottom of the generated welcome image/embed. <br />See below for the variables that can be inserted into this message. | `string` | Welcome to the server! | `IMAGE|EMBED`
| avatar | If enabled, the joining user's avatar will be included in the welcome image/embed (if also enabled). This is not used if neither an image or embed is enabled. | `toggle` | `enabled` | `IMAGE|EMBED`
| username | If enabled, the joining user's avatar will be included in the welcome image/embed. This is not used if neither an image or embed is enabled. | `toggle` | `enabled` | `IMAGE|EMBED`


## Variables

The `message` and `text` support variables. When a welcome message is generated, variables are replaced with information about the specific user who just joined the server.

| Variable Name | Inserted Content 
| ---           | ---
| &name | The username of the user who joined the server.
| &mention | Mention the user who joined the server. Will only "ping" the user if used in `message`, as mentions in Discord embeds do not actually ping.
| &count | The current member count of the server. Can also be interpreted as member "number": `You are member #&count`

# Testing Welcomer Configuration

The current welcomer configuration can be tested without requiring a user to join the server by running the command `welcome test`. This command will simulate that the user running it has just joined the server. 

# Resulting Welcome Styles

Based on the configuration table above, the bot will generate a welcome message when users join your server. 

    This information repeats the configuration table above in a more visual manner.

1. If `message` is set, it will be sent as text, with any variables replaced by values corresponding to the user who joined the server.

2. If ONLY `message` is set by disabling all other options, a simple welcome text message will be generated and used.

### Only Text Config/Example (other fields disabled/cleared as shown in first message)

![](https://i.imgur.com/OlRMo2Y.png)

3. If at **least** `image` is set, a **custom welcome image** will be generated and used. 

### Image Config/Example

![](https://i.imgur.com/buVkVkW.png)

### Color-Altered Example

![](https://i.imgur.com/1qBAkhP.png)
![](https://i.imgur.com/9kajo7A.png)

### Embed-Only Example (same fields as image, but with `image` unset)

4. If `image` is NOT set, AND at least one `EMBED` property is set/enabled, a Discord **embed** will be generated and used.

![](https://i.imgur.com/GQvQirF.png)