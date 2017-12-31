This bot has a bunch of extra commands that are pretty useless, so I'm only going over the basic, most used, commands.

# Audio Playback
## .ytfl \<search query>
This command will search youtube for whatever you entered and play the first result

## .np
Now Playing will show the current audio playing, and how long is left in it.

## .yt/.play \<URL>
Both .yt and .play trigger the same command, they take a URL to any compatible audio source on the internet.
The bot uses Lavaplayer to handle audio playback
### Compatible audio sources
    YouTube
    SoundCloud
    Bandcamp
    Vimeo
    Twitch streams
    HTTP URLs

## .queue/.q/.list
Lists all audio sources that have been queued up

## .yts \<search query>
Searches youtube for whatever you entered, then returns the top 3 results for it so you can select one.

## .skip
Skips to the next audio source in the queue

## .stop
Stops the current audio source and clears the queue

## .volume \<0-100>
Sets the playback volume, this can be limited using [this command](https://github.com/ripxfrostbite/karren-sama/wiki/Extra-Configuration#maxvolume)

# Extra/fun commands
## .remind <@user> [time (12 hours 2 minutes)] that [Message]
Reminders can be used to send a message to a user either when they return (Leave the time blank) or at a specific time.
The reminder will be sent in the same channel it was created in.

![Ex](http://potato.moe/uploads/botwiki/Discord_2017-12-30_21-34-43.png)

## .roll
This command will role a d100 to attempt to clear a difficulty check, if you clear it you gain a random coloured role.
If you miss the difficulty you must wait 6 hours to roll again, if you clear it you will need to wait a couple days to roll again.

A nat 0 will cause you to lose your colour and a nat 100 can give people around you colours!

## .temp \<temp channel name>
This creates a temporary voice channel if the admin has configured it, it will last 24 hours, or until it is empty.

## .8ball
Checks the magic 8 ball for the answer to your question

## .owl/.owlex \<Battletag#1234>
Gets stats for your Overwatch account, only works for PC account.

## .osu/.osuex \<Username>
Gets stats for your osu! account

## .help
Private messages you with all of the commands the bot has, alot of them are pretty useless.