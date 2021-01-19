# 📚 Translation Commands

The `translate` command can be used to translate text to/from other languages. 

The list of supported languages can be found on the [Microsoft Azure site.](https://docs.microsoft.com/en-us/azure/cognitive-services/translator/language-support)

# Simple translation to your 'default' language with `translate` (most common)

`translate` can be ran without any language specified if you just want to translate all messages to your 'default' target language.

Usage: `translate <text>`

Example: `translate おはようございます`

Outputs:

![](https://i.imgur.com/X5Ps0GE.png)

This language can be changed using the `setlang` command as mentioned below.

## Set the 'default' target language with `setlang`

The `setlang` command will change the default translation target language. By default, this is `en` (English).

Usage: `setlang <language name or code>`

The list of supported languages can be found on the [Microsoft Azure site.](https://docs.microsoft.com/en-us/azure/cognitive-services/translator/language-support)


# Specifying the 'target' language for some text (common)

Specifying a `!language` flag will translate your text into a specific language within that one command only. 

Usage: `translate !lang <text>`

Example: `translate !jp good morning`

Outputs:

![](https://i.imgur.com/pIU0E5z.png)

# Specifying the 'source' language for some text (uncommon) 

If the detected language is wrong you can specify the 'source' language manually with the `#language` flag.

Usage: `translate #language <text>`

This would translate from `language` into your 'default' language. If needed, these flags can be combined and both 'source' and 'target' languages can be specified:

Usage: `translate !lang#lang <text>`

Example usage: `translate !jp#en おはようございます` (in this case, this would yield the same output as simply running `translate おはようございます`)