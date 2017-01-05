A minimal summary of the components and their purpose. See also [notes/manifest.txt](https://github.com/diemastermonkey/stageghost/blob/master/notes/manifest.txt)
**Important**: The kit currently contains tools needed to run both a StageGhost-powered livestream **and** a Freesound-powered ANSI-animated ambient noise machine. These are separated below into "StageGhost" and "DronesoundTV", and will eventually be separate kits. For now...

# StageGhost Components
ytTools-Startup     For launching ytTools from crontab @reboot
ytRefreshTokens     Keeps OAuth refresh tokens up to date
ytRefreshTokensLoop Simply loops ytRefreshTokens
ytCheck             Checks dronetv.channelid for messages
ytCheckLoop         Loops re-check
ytSinglePost        Posts single string to dronetv.channelid
ytMessageDelete     Deletes (arg) msgid from channel ('disappearing ink')
ytUserInfo          Gets user profile pic etc for displays, sub status
ytUserSubscribe     Subscribe to (arg) channelid ('sub' command)
ytCheapBan          Ban (arg) user (by ch id) for 3 min? Curse-hammer.
ytPermaBan          Rarely used variant ;)
ytUserDossier       RETIRED: ascii-based shoutout
ytAuthInit          INCOMPLETE: First-time setup
ytGetStreamIDs      INCOMPLETE: First-time setup
# PanelServer
PanelServer         Optional: Python HTTP serving loop
PanelServerRefresh  Old school caveman dynamic
PanelServer-startup To launch from crontab @reboot
# Config
PanelServer.theme   Theme in use
themes/*
config/dronetv.*
youtube-api-channelid.txt  DISUSED? Verify asap! --v
youtube-api-key[s].txt
ytAccessToken-*
ytAPIKey.txt               ?
ytChannelID.txt
ytLiveChatID.txt
ytLiveVideoStreamID.txt
ytOAuthToken.json, ytOAuthToken.txt
token.txt            ???

# DronesoundTV Components
...
