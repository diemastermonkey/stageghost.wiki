# **Almost ready for you!** 
See it in action at http://youtube.com/dronesoundtv or read the [DTV User's Guide](https://docs.google.com/document/d/1RIjdt0-NWft7Inn0GdLpTTwE3QejkxU8J4bpz_JoyJw/pub). 
See also [file manifest](https://github.com/diemastermonkey/stageghost/blob/master/notes/manifest.txt), [configuration files] (https://github.com/diemastermonkey/stageghost/wiki/Configuration-Files) and [known issues](https://github.com/diemastermonkey/stageghost/issues)

# StageGhost Chatbot for Livestreams and Automated Channels

* **Designed for Raspberry Pi**
* Supports **YouTube** (Twitch and Facebook in the works)
* Advanced venue control from chat and back-end
* Exclusive automation features, extensible "general commands system"
* User-controlled visual themes and user personalization
* "Sub-back bot", "hype", and other unique community promotion features
* Weird "background noise" feature that's difficult to extricate
* Coming soon as a service

# What's in the Kit
This is just short of production-ready: All parts are included, but there are outrageous prerequisites and some manual configuration may be required. We are working on a proper 'setup' script, but if you're brave, these details may prove enough.

# Outrageous Prequisites
* **Currently tested only on Raspberry Pi B, Raspbian GNU/Linux 8** 
* Your own [YouTube API](https://github.com/diemastermonkey/stageghost/wiki/YouTube-API-Setup) Key, OAuth ClientSecret and ClientID
* A YouTube channel, with livestreaming enabled
* Your own streaming software (like [OBS](https://obsproject.com/download)), with window capture
* Optional: [Freesound.org API key](http://www.freesound.org/home/login/?next=/apiv2/apply) for ambient 'Dronesound'
* Optional: [SoundCloud API key](http://soundcloud.com/you/apps) for music jukebox features

# Setup and Installation
Your mileage may vary: Check for errors in output at each step before proceeding to the next.

## System Setup
1. Get a Raspberry Pi. Setup and test Raspbian (Jessie Lite is fine), and networking.
1. Log-in to the pi via SSH or terminal. Note: Operation only tested under the 'pi' account.
1. Download or clone the entire [GIT hub](https://github.com/diemastermonkey/stageghost). Put it in **/pub/kits/sonicmonkeypi**. Don't ask why.
1. Carefully read [**notes/dtv-install**](https://github.com/diemastermonkey/stageghost/blob/master/notes/dtv-install). You could just run it from the install directory with `sh notes/dtv-install`, but even if it fails the components covered in it **must** be installed and ready-to-go. Notably, CPAN installs trouble some Linuxes.

## Initial Configuration
1. From the install directory, run `./PanelServer-startup`. If it doesn't start, fix it before proceeding.
1. Go to **http://your-raspberrypi-ip:8000/cgi-bin/setup** in a browser, replacing **your-raspberrypi-ip** with its IP address. This will make the next steps easier.
1. Get your [Google YouTube API creds](https://github.com/diemastermonkey/stageghost/wiki/YouTube-API-Setup) from [Google Developer Console](https://console.developers.google.com/apis/credentials). For more help, [read this](https://github.com/diemastermonkey/stageghost/wiki/YouTube-API-Setup).
1. Use the 'setup' page to set **dronetv.youtubeapikey**, to your YouTube API Key (or edit the file config/dronetv.youtubeapikey manually).
1. Set **dronetv.youtubeclientid** to your YouTube API ClientID
1. Set **dronetv.youtubeclientsecret** to your YouTube Client Secret
1. (Retired: Skip this step) Set **dronetv.channelid** to your YouTube Channel ID.

## Start Your Livestream
Before continuing, **start your livestream**. It must be public, or the bot can't get to it. Make sure chat is enabled and working.

## Configure Authentication, Authorization
1. (New!) Does the setup page show a note about "Authentication setup", with a link? Click the link.
1. (Alternatively...) In the install directory, run `./ytAuthInit` and open the URL in a browser.
1. Approve access for the bot. Be sure to use the account that owns the live stream.
1. If the "oauth2callback" fails (likely), just copy the part after `code=` from the location bar URL
1. Use the setup page to paste the code into **sg.yttemptoken** - or do so manually.
1. Run `./ytValidateTokens` - check carefully for errors in the output.
1. Run `./ytGetStreamIDs` - watching for errors...
1. Run `./ytRefreshTokens` - and we're checking, and we're watching...
1. Finally, run `./ytTools-startup` - watch for errors.
1. To be safe, take a look at **dronetv.livestreamid**, **dronetv.livechatid** and **dronetv.channelid**. These are updated by `./ytGetStreamIDs`. If they don't look right, something is broken. Fix before continuing.
1. Tips: `./ytAuthInit` gives a list of next steps. When in doubt, follow that list. The logs in the setup page are ugly, but will help chase-down errors

## Testing on the Livestream
1. If, impossibly, everything has worked, the bot will post a "Hello" of some sort to your live stream chat.
1. If not, check the setup ui (or *.log, *.debug files) for insight. 
1. The command `./ytSinglePost 'Hello world'` is a handy test. It posts to chat, when working. It creates a log in 'setup', when it's not.
1. Re-starting from the `./ytAuthInit` step above is a good option.
1. See also the complete listing of config/* files at https://github.com/diemastermonkey/stageghost/wiki/Configuration-Files

# It Worked? You're Gold!
1. Go to http://your-raspberrypi-ip:8000 - you should see the "PanelServer" display there.
1. Capture and display this window in OBS or other streaming software.
1. Consider adding the startup script to your boot crontab: `@reboot sudo -u pi "/pub/kits/sonicmonkeypi/DroneTV-startup"`
1. Alternatively, add only the startup scripts you need: `./ytTools-startup`, `./PanelServer-startup`
1. Schedule recurring jobs to purge logs: the `commands/.purgelogs` does this, or could be a guide for your own.
1. Edit configuration files to suit your taste, using the setup page or manually. You may want to adjust **dronetv.titles**, **dronetv.subcheck**, **dronetv.notetime**, and others
1. Take a look at - or run - `./AttractMode`. It periodically changes titles, music, themes, etc.
1. Take a look at the scripts in the `commands` sub-directory: They demonstrate how to use almost every feature, and how to connect them to chat

# Advanced: Enable Dronesound
1. Get a Freesound.org API Key (you will have to join): http://www.freesound.org/apiv2/apply
2. Use the **setup** page to set your dronetv.freesoundtoken to your API key
3. Run `./DroneTV-kludgeloop` or `./DroneTV` manually, or out of `./DroneTV-startup`
4. Examine the files in the **moods** directory, and the `commands/mood` command for hints

## Coming Soon: Enabling SoundCloud, Adding Custom Commands, Editing and Creating Themes, Secret and Elite Commands
