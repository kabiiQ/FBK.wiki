# ℹ Command List

This page serves as a simple list of all bot commands with a link to their wiki page for further assistance. 

# Music Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| bass | bassboost, bboost | [[Music-Player#audio-manipulationfilters]]
| dt | doubletime | [[Music-Player#audio-manipulationfilters]]
| nightcore | nc | [[Music-Player#audio-manipulationfilters]]
| daycore | dc | [[Music-Player#audio-manipulationfilters]]
| reset | none | [[Music-Player#audio-manipulationfilters]]
| pitch | setpitch, playbackpitch | [[Music-Player#audio-manipulationfilters]]
| speed | rate, playbackrate, playback | [[Music-Player#audio-manipulationfilters]]
| search | select, selectfrom | [[Music-Player#playing-audio]]
| playfrom | playfromsource, usesource | Undocumented
| restart | reconnect | Undocumented 
| summon | join | [[Music-Player#playing-audio]]
| sample | preview, limit | [[Music-Player#playback-manipulation]]
| sampleto | playuntil, limitto | [[Music-Player#playback-manipulation]]
| seek | position | [[Music-Player#playback-manipulation]]
| ff | fastforward, forward | [[Music-Player#playback-manipulation]]
| rewind | back, backward, backwards | [[Music-Player#playback-manipulation]]
| pause | pausequeue | [[Music-Player#queue-manipulation]]
| resume | unpause, resumequeue, unpausequeue | [[Music-Player#queue-manipulation]]
| volume | setvolume, vol | [[Music-Player#audio-manipulationfilters]]
| shuffle | randomize | [[Music-Player#queue-manipulation]]
| remove | unqueue,  removequeue | [[Music-Player#queue-manipulation]]
| clear | empty | [[Music-Player#queue-manipulation]]
| queue | listqueue, songs, q | [[Music-Player#queue-information]]
| music | np, nowplaying, song | [[Music-Player#queue-information]]
| loop | none | [[Music-Player#queue-manipulation]]
| skip | voteskip, skipsong | [[Music-Player#queue-manipulation]]
| fskip | forcefskip, fskipsong, skipf | [[Music-Player#queue-manipulation]]
| play | addsong, queuesong | [[Music-Player#playing-audio]]
| playlist | listplay | [[Music-Player#playing-audio]]
| fplay | forceplay | [[Music-Player#playing-audio]]
| replay | repeat, requeue | [[Music-Player#playing-audio]]
| playnext | queuenext | [[Music-Player#playing-audio]]

# Role Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| autorole | auto-role | [[Auto-Roles]]
| createset | addset, exclusiveset, createtrack, exclusive, exclusiveroles | Undocumented
| removeset | removeexclusiveset, removetrack | Undocumented
| editset | editexclusiveset, edittrack | Undocumented
| listsets | listset, listexclusivesets, listtracks | Undocumented
| unlock | unlockrole, enablerole, roleunlock | [[Command-Roles#unlocking-roles]]
| lock | lockrole, disablerole, rolelock | [[Command-Roles#locking-roles]]
| roles | selfroles, listselfroles, unlockedroles, listunlockedroles, availableroles, gimmeroles, iamroles, openroles | [[Command-Roles#listing-unlocked-roles-with-roles]]

# Feature Configuration Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| features | channelfeatures, config, channel | [[Configuration-Commands#the-config-command-channel-features]]
| channels | featurechannels, channelconfigs, channelfeatures | [[Configuration-Commands#listing-enabled-channel-features-in-the-server]]
| serverconfig | configserver, guildconfig, configureguild, configureserver, guildsettings, guildfeatures | [[Configuration-Commands#the-serverconfig-command]]
| listtracker | animetracker, malconfig, animeconfig, mangaconfig, animelistconfig, trackerconfig, kitsuconfig | [[Anime-List-Tracker#configuration]]
| log | botlog, editlog, editbotlog, botlogedit, modlog, editmodlog, edit-modlog, edit-botlog | [[Moderation-Logs]]
| musicbot | musicconfig, musicsetup, music, musicsettings | [[Music-Player#configuration]]
| streamconfig | twitchconfig, streamtracker, twitchtracker, configtwitch, twitchembed, streamembed, configstreams, twitchsettings, streamsettings | [[Livestream-Tracker#configuration]]

# Bot Configuration Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| whitelist | white-list | [[Configuration#using-a-command-blacklist-or-whitelist]]
| blacklist | black-list | [[Configuration#using-a-command-blacklist-or-whitelist]]
| prefix | setprefix, prefix-set, set-prefix, changeprefix | [[Configuration#changing-command-prefix-andor-suffix]]
| suffix | setsuffix, set-suffix, changesuffix | [[Configuration#changing-command-prefix-andor-suffix]]
| setguild | set-guild, set-server- myguild | Undocumented

# Echo Commands
| Command | Aliases | Documentation
| ---     | ---     | ---
| addcommand | add-command, command-add, commandadd, newcommand, editcommand, command-edit, edit-command | [[Echo-Commands#creating-a-command-with-addcommand]]
| modcommand | mod-command, command-mod, commandmod, editmodcommand | Undocumented
| removecommand | deldcommand, remcommand, deletecommand, remove-command | [[Echo-Commands#removing-a-command-with-removecommand]]
| echocommands | list-echocommands, echocommandlist | [[Echo-Commands#listing-existing-commands-with-echocommands]]

# Tracker Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| setfollow | followset, defaultfollow | [[Livestream-Tracker#content-creator-example-setting-a-default-channel]]
| mentionrole | setmentionrole, modifymentionrole, setmention | [[Livestream-Tracker#content-creator-example-setting-a-default-channel]]
| track | none | [[Livestream-Tracker#user-commands]] [[Anime-List-Tracker#commands]]
| follow | none | [[Livestream-Tracker#user-commands]]
| unfollow | none | [[Livestream-Tracker#user-commands]]

# Meta Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| ping | pong | [[Bot-Meta-Commands#ping]]
| bot | botinfo, botstats, uptime | [[Bot-Meta-Commands#bot-info-command]]
| command | cmd, commandinfo | [[Bot-Meta-Commands#command-information]]
| help | commands, info | Undocumented

# Moderation Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| drag | move, pull | [[Moderation-Commands#mass-drag-users-in-voice-channels]]
| prunemembers | none | Undocumented
| purge | cleam, prune | [[Purge-Messages#purging-by-specifying-the-number-of-messages-to-delete-purge]]
| purgefrom | purgeafter, cleanfrom, cleanafter, pruneafter | [[Purge-Messages#purging-by-specifying-the-first-message-id-to-delete-purgefrom]]
| purgebetween | cleanbetween, prunebetween | [[Purge-Messages#purging-by-specifying-the-first-and-last-messages-to-delete-purgebetween]]
| randomcolor | randomizecolor, newcolor | [[Moderation-Commands#randomizing-a-roles-color]]
| slowmode | setslowmode, set-slowmode | [[Moderation-Commands#generic-moderation-commands]]
| kick | kickmember | [[Moderation-Commands#generic-moderation-commands]]
| ban | banuser, userban, addban | [[Moderation-Commands#generic-moderation-commands]]
| pardon | unban, un-ban, removeban | [[Moderation-Commands#generic-moderation-commands]]

# RNG Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| roll | random | [[RNG-Commands#the-roll-command]]
| pick | choose, select | [[RNG-Commands#the-pick-command]]
| ask | question, 8ball, magic8ball, magic8 | [[RNG-Commands#the-ask-command]]
| coinflip | flip, coin, coin-flip, flipcoin, headsortails | [[RNG-Commands#the-flip-command]]
| garble | vinglish | [[Other-Commands#garble-text-]]

# Reminder Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| remind | reminder, setreminder, remindme | [[Utility-Commands#commands]]
| cancel | cancelreminder, remindercancel | [[Utility-Commands#commands]]

# Twitch Package

Undocumented package pending removal or finishing

| Command | Aliases | Documentation
| ---     | ---     | ---
| title | streamtitle, streamname 
| uptime | up-time
| linktwitch | twitchlink
| unlinktwitch | twitchunlink

# Internet Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| twitch | stream, twitchstream, ttv | [[Lookup-Commands#twitch-stream-lookup]]
| urban | ud, urbandictionary | [[Lookup-Commands#urbandictionary-lookup]]

# Discord Info Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| user | whoami, jointime | [[Discord-Info-Commands#user-info-summary-server-join-time]]
| avatar | getavatar, profilepic, pfp | [[Discord-Info-Commands#get-user-avatar]]
| icon | guildicon, guildavatar, guildimage, image | [[Discord-Info-Commands#get-server-icon]]
| screenshare | screen-share, share, sharescreen, screanshare | [[Utility-Commands#screenshare]]
| glitch | none | ;)
| server | serverinfo, guild, guildinfo | [[Discord-Info-Commands#get-server-info]]
| cleanroles | emptyroles | [[Moderation-Commands#removing-emptyunused-roles]]
| role | gimme, iam, iamnot, give, assign, self, selfrole, toggle, togglerole, roletoggle | [[Command-Roles#allowing-users-to-self-assign-roles]]
| ids | getids, allids, roleids | [[Discord-Info-Commands#get-all-ids-in-a-server]]
| timestamp | snowflakedate, checktimestamp, gettimestamp, timeof, timestampof, snowflaketime | [[Discord-Info-Commands#-get-the-timestamp-for-any-discord-id-snowflake]]
| id | none | [[Discord-Info-Commands#get-a-users-discord-id]]

# Other Commands Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| emojify | regional, letters, emojiletters, emojiletter, regionalindicator, emojitext, textemoji, textemojis, textmoji, textmojis | [[Other-Commands#text-to-regional-indicator-emoji-]]
| temp | tempchannel, createtemp, createtempchannel, temporarychannel, tempchan, temporarychan | [[Other-Commands#text-to-regional-indicator-emoji-]]


# Bot Admin Package
| Command | Aliases | Documentation
| ---     | ---     | ---
| playing | none | Undocumented BA
| watching | none | Undocumented BA
| listening | none | Undocumented BA
| streaming | none | Undocumented BA
| say | botsay | Undocumented BA