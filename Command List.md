# ℹ Command List

This page serves as a simple list of all bot commands with a link to their wiki page for further assistance. 

# Music Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| bass | bassboost, bboost | [[Music-Player#audio-manipulationfilters]]
| clear | empty | [[Music-Player#queue-manipulation]]
| daycore | dc | [[Music-Player#audio-manipulationfilters]]
| dt | doubletime | [[Music-Player#audio-manipulationfilters]]
| ff | fastforward, forward | [[Music-Player#playback-manipulation]]
| fplay | forceplay | [[Music-Player#playing-audio]]
| fskip | forcefskip, fskipsong, skipf | [[Music-Player#queue-manipulation]]
| loop | none | [[Music-Player#queue-manipulation]]
| music | np, nowplaying, song | [[Music-Player#queue-information]]
| nightcore | nc | [[Music-Player#audio-manipulationfilters]]
| pause | pausequeue | [[Music-Player#queue-manipulation]]
| pitch | setpitch, playbackpitch | [[Music-Player#audio-manipulationfilters]]
| play | p, addsong, queuesong | [[Music-Player#playing-audio]]
| playfrom | playfromsource, usesource | Undocumented
| playlist | listplay | [[Music-Player#playing-audio]]
| playnext | queuenext | [[Music-Player#playing-audio]]
| queue | listqueue, songs, q | [[Music-Player#queue-information]]
| remove | unqueue,  removequeue | [[Music-Player#queue-manipulation]]
| replay | repeat, requeue | [[Music-Player#playing-audio]]
| reset | none | [[Music-Player#audio-manipulationfilters]]
| restart | reconnect | Undocumented 
| resume | unpause, resumequeue, unpausequeue | [[Music-Player#queue-manipulation]]
| rewind | back, backward, backwards | [[Music-Player#playback-manipulation]]
| sample | preview, limit | [[Music-Player#playback-manipulation]]
| sampleto | playuntil, limitto | [[Music-Player#playback-manipulation]]
| search | select, selectfrom | [[Music-Player#playing-audio]]
| seek | position | [[Music-Player#playback-manipulation]]
| shuffle | randomize | [[Music-Player#queue-manipulation]]
| skip | voteskip, skipsong | [[Music-Player#queue-manipulation]]
| speed | rate, playbackrate, playback | [[Music-Player#audio-manipulationfilters]]
| summon | join | [[Music-Player#playing-audio]]
| volume | setvolume, vol | [[Music-Player#audio-manipulationfilters]]

# Games Package
| Command | Aliases | Documentation
| ---     | ---     | --- 
| c4 | connect4, 1v1* | | [[Games-(Connect-4)#starting-a-game]]

# Reminder Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| cancel | cancelreminder, remindercancel | [[Utility-Commands#commands]]
| remind | reminder, setreminder, remindme | [[Utility-Commands#commands]]

# Echo Commands
| Command | Aliases | Documentation
| ---     | ---     | ---
| addcommand | add-command, command-add, commandadd, newcommand, editcommand, command-edit, edit-command | [[Echo-Commands#creating-a-command-with-addcommand]]
| echocommands | list-echocommands, echocommandlist | [[Echo-Commands#listing-existing-commands-with-echocommands]]
| modcommand | mod-command, command-mod, commandmod, editmodcommand | Undocumented
| removecommand | deldcommand, remcommand, deletecommand, remove-command | [[Echo-Commands#removing-a-command-with-removecommand]]

# Tracker Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| mentionrole | setmentionrole, modifymentionrole, setmention | [[Livestream-Tracker#content-creator-example-setting-a-default-channel]]
| track | none | [[Livestream-Tracker#user-commands]] [[Anime-List-Tracker#commands]]
| tracker | usetracker, settracker, usetrack, settrack | [[Configuration#overriding-the-default-website-for-track-with-the-tracker-command]]
| rename | autorename, autoname, autochannelname | [[Livestream-Tracker#automatic-channel-renaming]]
| tracked | listtracked, whotracked | [[Livestream-Tracker#listing-tracked-streams-with-tracked]]

# Translator Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| translate | t, tl, tlate, transl | [[Translator#simple-translation-to-your-default-language-with-translate-most-common]]
| setlang | targetlang, setlanguage, translateto, tltarget, setlocale | [[Translator#set-the-default-target-language]]

# Welcome Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| welcome | welcomer, welcomecfg, welcomesetup | [[Welcoming-Users]]

# RNG Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| ask | question, 8ball, magic8ball, magic8 | [[RNG-Commands#the-ask-command]]
| coinflip | flip, coin, coin-flip, flipcoin, headsortails | [[RNG-Commands#the-flip-command]]
| garble | vinglish, pepega  | [[Other-Commands#garble-text-]]
| pick | choose, select | [[RNG-Commands#the-pick-command]]
| roll | random | [[RNG-Commands#the-roll-command]]

# Role Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| autorole | auto-role | [[Auto-Roles]]
| createset | addset, exclusiveset, createtrack, exclusive, exclusiveroles | Undocumented
| editset | editexclusiveset, edittrack | Undocumented
| listsets | listset, listexclusivesets, listtracks | Undocumented
| lock | lockrole, disablerole, rolelock | [[Command-Roles#locking-roles]]
| removeset | removeexclusiveset, removetrack | Undocumented
| roles | selfroles, listselfroles, unlockedroles, listunlockedroles, availableroles, gimmeroles, iamroles, openroles | [[Command-Roles#listing-unlocked-roles-with-roles]]
| unlock | unlockrole, enablerole, roleunlock | [[Command-Roles#unlocking-roles]]

# Starboard Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| starboard | starboardsetup, setupstarboard, starboardconfig, starboardcfg, starbored, starredboard, starbord, star, sb | [[Starboard]]
| starboard set | none | [[Starboard#creating-a-starboard-starboard-set]]
| starmessage | addstar, starboardmessage | [[Starboard#manually-adding-a-message-to-the-starboard-starmessage]]

# Feature Configuration Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| channels | featurechannels, channelconfigs, channelfeatures | [[Configuration-Commands#listing-enabled-channel-features-in-the-server]]
| features | channelfeatures, config, channel | [[Configuration-Commands#the-config-command-channel-features]]
| listtracker | animetracker, malconfig, animeconfig, mangaconfig, animelistconfig, trackerconfig, kitsuconfig | [[Anime-List-Tracker#configuration]]
| log | botlog, editlog, editbotlog, botlogedit, modlog, editmodlog, edit-modlog, edit-botlog | [[Moderation-Logs]]
| musicbot | musicconfig, musicsetup, music, musicsettings | [[Music-Player#configuration]]
| serverconfig | configserver, guildconfig, configureguild, configureserver, guildsettings, guildfeatures, servercfg, guildcfg | [[Configuration-Commands#the-serverconfig-command]]
| streamcfg | ytcfg, youtubeconfig, ytconfig, streamcfg, streamconfig, twitchconfig, streamtracker, twitchtracker, configtwitch, twitchembed, streamembed, configstreams, twitchsettings, streamsettings | [[Livestream-Tracker#stream-notification-configuration]]
| yt | youtube, ytconfig, youtubeconf, youtubeconfig | [[Livestream-Tracker#-youtube-tracker-configuration-with-youtube]] 
| twitter | twit, twtr, twitr, twiter | [[Twitter-Tracker]]
| reactions | reaction, reactioncfg | [[Configuration-Commands#the-reactions-command]]


# Bot Configuration Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| blacklist | black-list | [[Configuration#using-a-command-blacklist-or-whitelist]]
| prefix | setprefix, prefix-set, set-prefix, changeprefix | [[Configuration#changing-command-prefix-andor-suffix]]
| setguild | set-guild, set-server- myguild | Undocumented
| suffix | setsuffix, set-suffix, changesuffix | [[Configuration#changing-command-prefix-andor-suffix]]
| whitelist | white-list | [[Configuration#using-a-command-blacklist-or-whitelist]]

# Meta Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| bot | botinfo, botstats, uptime, version | [[Bot-Meta-Commands#bot-info-command]]
| help | command, cmd, commandinfo | [[Bot-Meta-Commands#command-information]]
| ping | pong | [[Bot-Meta-Commands#ping]]

# Moderation Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| ban | banuser, userban, addban | [[Moderation-Commands#generic-moderation-commands]]
| drag | move, pull | [[Moderation-Commands#mass-drag-users-in-voice-channels]]
| kick | kickmember | [[Moderation-Commands#generic-moderation-commands]]
| pardon | unban, un-ban, removeban | [[Moderation-Commands#generic-moderation-commands]]
| prunemembers | none | Undocumented
| purge | clean, prune | [[Purge-Messages#purging-by-specifying-the-number-of-messages-to-delete-purge]]
| purgebetween | cleanbetween, prunebetween | [[Purge-Messages#purging-by-specifying-the-first-and-last-messages-to-delete-purgebetween]]
| purgefrom | purgeafter, cleanfrom, cleanafter, pruneafter | [[Purge-Messages#purging-by-specifying-the-first-message-id-to-delete-purgefrom]]
| randomcolor | randomizecolor, newcolor | [[Moderation-Commands#randomizing-a-roles-color]]
| slowmode | setslowmode, set-slowmode | [[Moderation-Commands#generic-moderation-commands]]

# Twitch Package

Undocumented package pending removal or finishing

| Command | Aliases
| ---     | --- 
| linktwitch | twitchlink
| title | streamtitle, streamname 
| unlinktwitch | twitchunlink
| uptime | up-time

# Internet Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| twitch | stream, twitchstream, ttv | [[Lookup-Commands#twitch-stream-lookup]]
| urban | ud, urbandictionary | [[Lookup-Commands#urbandictionary-lookup]]

# Discord Info Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| avatar | getavatar, profilepic, pfp, ava, avi, pic | [[Discord-Info-Commands#get-user-avatar]]
| cleanroles | emptyroles | [[Moderation-Commands#removing-emptyunused-roles]]
| glitch | none | ;)
| icon | guildicon, guildavatar, guildimage, image | [[Discord-Info-Commands#get-server-icon]]
| id | none | [[Discord-Info-Commands#get-a-users-discord-id]]
| ids | getids, allids, roleids | [[Discord-Info-Commands#get-all-ids-in-a-server]]
| role | gimme, iam, iamnot, give, assign, self, selfrole, togglerole, roletoggle | [[Command-Roles#allowing-users-to-self-assign-roles]]
| screenshare | screen-share, share, sharescreen, screanshare | [[Utility-Commands#screenshare]]
| server | serverinfo, guild, guildinfo | [[Discord-Info-Commands#get-server-info]]
| timestamp | snowflakedate, checktimestamp, gettimestamp, timeof, timestampof, snowflaketime | [[Discord-Info-Commands#-get-the-timestamp-for-any-discord-id-snowflake]]
| user | whoami, jointime | [[Discord-Info-Commands#user-info-summary-server-join-time]]

# PS2 Package
| Command | Aliases
| ---     | ---     
| psoutfit | ps2outfit:tag, ps2outfit, psfit, ps2fit 
| pswho | ps2player, ps2who, psplayer, pswhois, ps2whois
| psservers | ps2servers, ps2status, psservers, pservers, psstatus, psserver
| psoutfit:name | ps2outfit:name, psfit:name, ps2fit:name

# Other Commands Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| emojify | regional, letters, emojiletters, emojiletter, regionalindicator, emojitext, textemoji, textemojis, textmoji, textmojis | [[Other-Commands#text-to-regional-indicator-emoji-]]
| temp | tempchannel, createtemp, createtempchannel, temporarychannel, tempchan, temporarychan | [[Utility-Commands#creating-a-temporary-voice-channel-with-temp]]

# Bot Admin Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| listening | none | Undocumented BA
| playing | none | Undocumented BA
| say | botsay | Undocumented BA
| streaming | none | Undocumented BA
| watching | none | Undocumented BA