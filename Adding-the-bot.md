So, you want to add Karren-sama to your discord.

It's pretty easy, you just need to go to [this link](https://discordapp.com/api/oauth2/authorize?client_id=166675803843723264&scope=bot&permissions=0)

Now that you've done that the bot should have joined your discord, we've got a bit of setup to do to take full advantage of the bots "useful" features. Feel free to skip them if you don't wish to use them, the commands will be useless if nothing is setup.

## Role Rolling

Rolling for roles is one of the more unique features of this bot, by adding special roles to your discord you can let users roll to attempt to acquire them, it's usually used to give people coloured names, but you can use the roles for anything really.

This feature requires the most setup, first off, you'll need to add some lotto roles, like this.
![Ex3](http://potato.moe/uploads/botwiki/Discord_2017-12-30_20-46-52.png)

The important part of the role is the name, all roles that can be rolled for must start with "lotto-", anything after that doesn't matter.

Second part is the position of these roles, you'll want them to be above other roles that have colours so that the lotto roles colour will override others, you can also disable colours of other roles if you want.

Lastly, the bot need to have a role with Manage Roles enabled that is above all the lotto roles, so that it can apply those roles to people.

Once that's done you can use .roll to roll for a role. I would also recommend a channels specific for people to use commands in, as rolling tends to happen, alot.

### A Discord after rolling begins
![Rolling](http://potato.moe/uploads/botwiki/Discord_2017-12-30_20-51-40.png)


## Temporary Voice Channels

Temporary voice channels are voice channels that users can create using a bot command, they last 24 hours then, if noone is left in them, get deleted. If someone is in when it tries to delete it the bot will add 1 hour to the timer.

To enable this feature you will need to add a category called "Temp Voice Channels" to your discord, you can also limit the amount of channels by using "Temp Voice Channels - [Amount]".
### No limit
![Ex1](http://potato.moe/uploads/botwiki/Discord_2017-12-30_20-40-42.png)
### Limited
![Ex2](http://potato.moe/uploads/botwiki/Discord_2017-12-30_20-41-07.png)
