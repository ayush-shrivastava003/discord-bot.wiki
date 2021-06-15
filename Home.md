# moistpotato's bot
moistpotato's bot is a template for new programmers like myself to program a Discord bot! It's written entirely in Python for simplicity. It features basic functions, a connection to the Reddit and Google APIs, and is designed to be as user-friendly as possible. This will cover everything you need to know about the bot.

## table of contents
* basic information - developer and user
* faq
* rules for use
* credits

## basic information


### developer

This bot is designed with simplicity in mind. I'm definitely not the best programmer, but I have tried my best to make this as simple and easy as possible to set up. I'll go over how to do this.

**Note that this bot will require your reddit username and password to function. If you choose to upload your own version of this bot to GitHub, add config.json to .gitignore.**

#### read over the rules

Please read over the rules for using this first. You can use this bot template however you want, but I'd like some credit. Those rules will prevent my work from being taken without credit.

#### download the latest release

Once you've followed all the instructions in the rules section, download the latest release in the Releases section. This will let you get all the code without cloning the repo.

#### register new discord/reddit bots

You'll need to register a discord bot and a reddit bot in order to access their APIs. Let's start with Discord:

1. Go to https://discord.com/developers
2. 

Now for Reddit:

1. Go to https://old.reddit.com/prefs/apps
2. 

#### include your bot information

Navigate to the /res/ folder and create a new file called "config.json". You'll need a few things for this (not in any specific order, but they all need to be there):

* The token for your Discord bot
* The client ID for your Reddit bot
* The client secret for your Reddit bot
* The user agent for your Reddit bot
* Your Reddit username
* Your Reddit password

Once again, remember to add this file to .gitignore if you're uploading it to GitHub. This information can cause someone else to configure your bot and enter your Reddit account.

#### start up the bot

Go to your terminal and type:

    cd (...)/moistpotatos-bot/src/

Replace the ellipsis for the path to /moistpotatos-bot/. This will let you enter a terminal command without giving the full path of the file. The next command will depend on your OS.

*For Mac or Linux:* `python3 main.py`
*For Windows:* `py main.py`

If you're encountering an error that says that "py" or "python3" is not recognized, make sure you have installed Python properly.

### user



## faq


## rules for use

## credits