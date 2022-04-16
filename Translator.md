# 📚 Translation Commands 

The `/translate` command can be used to translate text to/from other languages. 

# Simple translation to your 'default' language with `/translate` (most common)

`/translate` can be ran without any language specified if you just want to translate all messages to your 'default' target language.

Outputs:

![](https://i.imgur.com/f4PRrpN.png)

This language can be changed using the `setlang` command as mentioned below.

## Set the 'default' target language with `/setlang`

The `/setlang` command will change the default translation target language. By default, this is `en` (English).

# Triggering a translation with reactions

Reacting to a message with 🗣 (`:speaking_head:`) will request a translation of that message, including embedded link previews, into the guild's [default target language.](Translator#set-the-default-target-language-with-setlang)

Users can only request a translation to be sent if they have permission to speak in that channel. This feature can be further disabled guild-wide if required in the server's configuration. `servercfg reactiontl disable`.

# Specifying the 'target' language for some text (common)

Specifying the `to` option will translate your text into a specific language within that one command only. 

Outputs:

![](https://i.imgur.com/56XmX4v.png)

# Specifying the 'source' language for some text (uncommon) 

If the detected language is wrong you can specify the 'source' language manually with the `from` option.
