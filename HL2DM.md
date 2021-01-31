# Installation instructions:
## Base installation
Follow instructions [here](https://developer.valvesoftware.com/wiki/SteamCMD#Linux)

## Mods, plugins etc
### 1: Install Metamod:source
[Website](https://www.sourcemm.net/)

[Wiki](https://wiki.alliedmods.net/Metamod:Source)

### 2: Install sourcemod
[Github](https://github.com/alliedmodders/sourcemod)

[Install instructions](https://wiki.alliedmods.net/Installing_SourceMod)

### 3: Install quakesounds
[Link to forum thread with downloads](https://forums.alliedmods.net/showthread.php?t=224316)

I have also downloaded the files to the shared drive folder "Wetfjord" in case they disappear from the net.

**TL;dr:**
Download Quake_Sounds_v3.zip, extract contents of GameServer folder into your servers game folder (and FastDL to your fastdl server if you have one).
Compile the plugin using "Get Plugin", place this in '<game>/addons/sourcemod/plugins/'.

Note to self: How do i compile using "Get Plugin"?

### 4. Map voting
`mv /steam/hl2dm/hl2mp/addons/sourcemod/plugins/disabled/mapchooser.smx /steam/hl2dm/hl2mp/addons/sourcemod/plugins/`

`mv /steam/hl2dm/hl2mp/addons/sourcemod/plugins/disabled/rockthevote.smx /steam/hl2dm/hl2mp/addons/sourcemod/plugins/`

Edit `/steam/hl2dm/hl2mp/cfg/mapcycle.txt` and add a newline for every map you want to have in the cycle. Only maps in the cycle can be voted on!

Example:

```
dm_killbox_kbh
dm_killbox_3box_01
```
### 5. Adding custom maps
Add the custom maps to the following folder: 

`/steam/hl2dm/hl2mp/maps/`

Filenames should end with .bsp

If you use fastDL (we do) also add them to the corresponding folder on the webserver. For example here: [Link](https://wetfjord.eu/hl2dm/)


# Managing bans:
## Using the server console:
1. Get the list of users currently logged in by typing `status` in the server console
1. Ban and kick a user by doing the following command: `banid <minutes> <uniqueid> kick`. 0 minutes is a permanent ban.
1. Write the banned list to disk by doing: `writeid`

[Source](https://support.steampowered.com/kb_article.php?ref=7612-KIMZ-9654)

## Using the admin menu of sourcemod:

write !admin in the ingame chat. If nothing happens check if you have `cl_showpluginmessages` (ingame console) set to 1. 

Choose "manage players". The rest explains itself.
