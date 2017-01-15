The current kit requires you provide your own YouTube API keys, but they're free. Here's how to get them.

# Google Developer Console Access
1. Go to https://console.developers.google.com - use the account you want to run the bot under.
1. Agree to all the terms and such
1. Once in the console, create a project using "**Create project**" at the top. The name is unimportant.
1. Enable the YouTube API at https://console.developers.google.com/apis/api/youtube/

# Creating Credentials

1. Go to your project's credentials at https://console.developers.google.com/apis/credentials
1. Create an **API key** using "Create credentials" (don't create a service account key). Save the key, you need it shortly.
1. Create am **OAuth client id** the same way. Choose the 'other' option (though it doesn't matter). Save both the **Client ID** and **Client secret** you'll need them both.

# Configure StageGhost

Use the setup page at **http://yourraspberrypi:8000/cgi-bin/setup**, or manually edit the following files, to set them accordingly. 
Continue the [configuration process] (https://github.com/diemastermonkey/stageghost/wiki#configuration).







