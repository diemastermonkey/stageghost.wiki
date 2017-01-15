# **Almost ready!** 
See it in action at http://youtube.com/dronesoundtv

See also [file manifest](https://github.com/diemastermonkey/stageghost/blob/master/notes/manifest.txt), [configuration files] (https://github.com/diemastermonkey/stageghost/wiki/Configuration-Files) and [known issues](https://github.com/diemastermonkey/stageghost/issues)

# StageGhost Chatbot for Livestreams and Automated Channels

* **Designed for Raspberry Pi**
* Supports **YouTube** (Twitch and Facebook in the works)
* Chat- and server-controlled livestream manipulation
* Extensive automation features, easily extended "general commands", unique, user-controlled screen layouts, "Sub-Back Bot" and other exclusive features
* Weird "background noise" feature that's difficult to extricate
* Coming soon as a service?

# What's in the Kit
This can hardly be described as an install kit. All of the right programs are included, but you will need to meet outrageous prerequisites, and some manual configuration may be required to get it running. We are working on a proper 'setup' script, but if you're brave, these details should help.

# Outrageous Prequisites
* **Currently tested only on Raspberry Pi B, Raspbian GNU/Linux 8** 
* Your Own YouTube API Key, OAuth ClientSecret and ClientID
* A YouTube channel, with livestreaming enabled - obviously
* Your own streaming software (like OBS), with window capture

Extras...
* A Freesound.org API key (for 'DroneTV' background sound)
* A SoundCloud API key (for 'mix' music player command)

# Setup (Theoretically)
This procedure is almost certainly incomplete. Check for errors in output at each step before proceeding to the next.

## System Setup
1. Get a Raspberry Pi, setup and test Raspbian (Jessie Lite is fine). Set up networking.
1. SSH into the pi. Operation has only been tested under the 'pi' account.
1. Download or clone the entire GIT hub. You should put it in **/pub/kits/sonicmonkeypi** but not ask why.
1. Carefully read the file [**notes/dtv-install**](https://github.com/diemastermonkey/stageghost/blob/master/notes/dtv-install). You could run it, but it might fail and all the components covered in this file **must** be installed and ready-to-go. Importantly, the CPAN modules could fail on some systems. They must be operable: Test them before proceeding.

## Configuration
1. Run `./PanelServer-startup` from the install root directory. If it doesn't start, fix things before proceeding.
1. Go to **http://your-raspberrypi-ip:8000/cgi-bin/setup** in a browser, replacing **your-raspberrypi-ip** with its IP address. This will make troubleshooting the next steps easier.
1. Get your [Google YouTube API creds](https://github.com/diemastermonkey/stageghost/wiki/YouTube-API-Setup) from the [Google Developer Console](https://console.developers.google.com/apis/credentials). Read [this](https://github.com/diemastermonkey/stageghost/wiki/YouTube-API-Setup) for more help.
1. Edit **config/dronetv.youtubeapikey**, or use the setup page, to set it to your  YouTube API Key
1. Set **config/dronetv.youtubeclientid** to your YouTube API ClientID
1. Set **config/dronetv.youtubeclientsecret** to your YouTube Client Secret. Note: Open the "OAuth 2.0 Client ID" details on the Google Developer Console to see the client secret.
1. Set **config/dronetv.channelid** to your YouTube Channel ID. Tip: Hover over your name on one of your video pages, copy and paste that somewhere - the code at the end is your Channel ID. 

## Start Your Livestream
1. Before continuing, **Start your livestream** if it isn't already running. It must be public, or the bot won't be able to get to it.
1. Make sure chat is enabled and working ok.

## Set Up Authentication, Authorization
1. In the install directory, run `./ytAuthInit`. It prints-out a URL. Open the URL in a browser...
1. Approve access for the bot. Be sure to use the account that owns the live stream.
1. If the "oauth2callback" (probably) fails, just copy the code directly from the resulting URL, and put it in the **config/dronetv.youtubeoauthtoken** file. Or use the setup ui to set the value.
1. Run `./ytGetStreamIDs` once manually. Check carefully for errors in the output. Fix before proceeding.
1. Run `./ytRefreshTokens` once manually. Check for errors in the output.
1. The log summaries in the **setup** ui will help in chasing-down errors

## Connecting the Livestream
1. Take a look at **config/dronetv.livestreamid**, **config/dronetv.livechatid** and **config/dronetv.channelid**. These are updated by `./ytGetStreamIDs`, so if they're not right, something is broken. Fix before continuing.
1. Try running `./ytTools-startup` - watch for errors. 
1. If, impossibly, everything has worked, the bot should have posted a "Hello" of some sort to your live stream chat.
1. Check the setup ui (or *.log, *.debug files) for insight, in the case of failures.
1. The command `./ytSinglePost 'Hello world'` is a useful test. It should post to your chat, when working.
1. See also, complete listing of config/* files at https://github.com/diemastermonkey/stageghost/wiki/Configuration-Files

# If That Actually Worked
1. Go to http://your-raspberrypi-ip:8000 - you should see the "PanelServer" display there. 
1. Capture and display this window in your OBS or other streaming software.
1. Consider adding the startup script to your reboot crontab: `@reboot sudo -u pi "/pub/kits/sonicmonkeypi/DroneTV-startup`
1. Alternatively, add only the startup scripts you need to your boot crontab: `./ytTools-startup`, `./PanelServer-startup`
1. Schedule recurring jobs to purge logs: the `commands/.purgelogs` does this, or could be a guide for your own.
1. Edit configuration files to suit your taste, or use the setup ui. You may want to adjust **dronetv.titles**, **dronetv.subcheck**, **dronetv.notetime**, **dronetv.maxnamelen** and others
1. Take a look at - or run - `./AttractMode`. It demonstrates automating titles, music, themes, etc.
1. Take a look at the scripts in the `commands` sub-directory: They demonstrate how to use almost every feature, and how to connect them to chat

# Advanced: Enable Dronesound
1. Get a Freesound.org API Key (you will have to join): http://www.freesound.org/apiv2/apply
2. Use the **setup** page to set your dronetv.freesoundtoken to your API key
3. Run `./DroneTV-kludgeloop` or `./DroneTV` manually, or out of `./DroneTV-startup`
4. Examine the files in the **moods** directory, and the `commands/mood` command for hints

# Coming Soon: Adding custom commands
