# Installation instructions:
## Base installation
Follow instructions [here](https://developer.valvesoftware.com/wiki/SteamCMD#Linux)

## Mods, plugins etc
###First: Install Metamod:source
[Website](https://www.sourcemm.net/)

[Wiki](https://wiki.alliedmods.net/Metamod:Source)

###Second: Install sourcemod
[Github](https://github.com/alliedmodders/sourcemod)

[Install instructions](https://wiki.alliedmods.net/Installing_SourceMod)

###Third: install quakesounds
[Link to forum thread with downloads](https://forums.alliedmods.net/showthread.php?t=224316)

I have also downloaded the files to the shared drive folder "Wetfjord" in case they disappear from the net.

TL;dr:
Download Quake_Sounds_v3.zip, extract contents of GameServer folder into your servers game folder (and FastDL to your fastdl server if you have one).
Compile the plugin using "Get Plugin", place this in '<game>/addons/sourcemod/plugins/'.

Note to self: How do i compile using "Get Plugin"?

Fourth: map voting
`mv /steam/hl2dm/hl2mp/addons/sourcemod/plugins/disabled/mapchooser.smx /steam/hl2dm/hl2mp/addons/sourcemod/plugins/
mv /steam/hl2dm/hl2mp/addons/sourcemod/plugins/disabled/rockthevote.smx /steam/hl2dm/hl2mp/addons/sourcemod/plugins/`

Edit `/steam/hl2dm/hl2mp/cfg/mapcycle.txt` and add a newline for every map you want to have in the cycle. Only maps in the cycle can be voted on!

Example:
`dm_killbox_kbh`
`dm_killbox_3box_01`





# Managing bans:
##Using the server console:
1. Get the list of users currently logged in by typing `status` in the server console
1. Ban and kick a user by doing the following command: `banid <minutes> <uniqueid> kick`. 0 minutes is a permanent ban.
1. Write the banned list to disk by doing: `writeid`

[Source](https://support.steampowered.com/kb_article.php?ref=7612-KIMZ-9654)

##Using the admin menu of sourcemod:

write !admin in the ingame chat. If nothing happens check if you have cl_showpluginmessages set to 1. Choose "manage players". The rest explains itself.
