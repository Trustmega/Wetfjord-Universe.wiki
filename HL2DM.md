# Installation instructions:
## Base installation
Follow instructions [here](https://developer.valvesoftware.com/wiki/SteamCMD#Linux)

## Mods, plugins etc
### Install sourcemod
[Github](https://github.com/alliedmodders/sourcemod)

### Install quakesounds
placeholder
https://forums.alliedmods.net/showthread.php?t=224316
https://steamcommunity.com/app/320/discussions/0/2268067547765426680/

### Map voting

### Admin mode
write !admin in the ingame chat. If nothing happens check if you have cl_showpluginmessages set to 1

# Managing bans:

1. Get the list of users currently logged in by typing `status` in the server console
1. Ban and kick a user by doing the following command: `banid <minutes> <uniqueid> kick`. 0 minutes is a permanent ban.
1. Write the banned list to disk by doing: `writeid`

[Source](https://support.steampowered.com/kb_article.php?ref=7612-KIMZ-9654)