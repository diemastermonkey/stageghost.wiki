# **We're not ready yet!**
# StageGhost: Chatbot for YouTube Livestreams/Automated Channels

* **Designed for Raspberry Pi**
* Supports YouTube. Twitter and Facebook in the works
* Extensive automation features
* Easily extended "general commands"
* Unique, realtime user-controlled screen layouts
* Chat- and server-controlled livestream manipulation
* "Sub-back" and other features found in no other bot
* Coming soon as a service, optionally

# What's in the "Hacker's Kit"
What's currently here can hardly be described as an install kit. All of the necessary programs are included, but you will need to meet some insane requirements, and much manual configuration will be required to get it running. We are working on a proper 'setup' script, but if you're brave enough, details here should help.

# Insane Requisites
* **Currently tested only on Raspberry Pi B, Raspbian GNU/Linux 8** 
* A YouTube API Key
* A YouTube OAuth ClientSecret and ClientID
* A YouTube channel - and Livestream, obviously

Extras...
* A Freesound.org API key (for 'DroneTV' background sound)
* A SoundCloud API key (for 'mix' command)

# Setup - Theoretically
1. This list is almost certainly incomplete:
1. Get a Raspberry Pi, setup and test Raspbian (Jessie Lite is fine). Set up networking.
1. SSH into the pi
1. Download or clone the entire GIT hub. You should put it in **/pub/kits/sonicmonkeypi** but not ask why.
1. Carefully read the file **notes/dtv-install**. You could run it, but it might fail and all the components covered in this file **must** be installed and ready-to-go. Importantly, the CPAN modules could fail on some systems. They must be operable, test them before proceeding.
1. Run `./PanelServer-startup` from the install root directory. If it doesn't start, fix things.
1. Go to `http://YourRaspberryPiIP:8000/cgi-bin/setup` in a browser - this will make troubleshooting easier
1. Edit **config/dronetv.channelid**, or use the setup UI, and set it to your YouTube Channel ID. Tip: Hover over your name one one of your video pages, copy and paste that somewhere - the code at the end is your Channel ID.
1. Edit **config/dronetv.youtubeclientid**, or setup, and set it to your YouTube API ClientID
1. Edit **config/dronetv.youtubeclientsecret**, set it to your YouTube Client Secret 
1. Run `./ytAuthInit`, which prints-out a URL. Open the URL in a browser.
1. Grant the bot access. Be sure to use the account that owns the live stream.
1. If the "oauth2callback" fails (probably), just copy the code directly from the resulting URL, and put it in the **config/dronetv.youtubeoauthtoken** file (or use the setup ui).
1. Run `./ytRefreshTokens` manually, at least once. Check for errors in the output.
1. (a bunch more...)
1. more...
1. Consider adding the startup script to your crontab reboot: `@reboot sudo -u pi "/pub/kits/sonicmonkeypi/DroneTV-startup`
1. Cont...
