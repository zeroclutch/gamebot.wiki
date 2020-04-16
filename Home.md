# Gamebot

### About

Gamebot is a bot for Discord, a popular social media platform focused on gaming.

See the README for more information about this bot and its features. 

### Creating a Game

If you want to contribute to Gamebot by developing a game, you need to get your very own copy of Gamebot.

> Warning ⚠️: This doesn’t work yet! Gamebot depends on a MongoDB server and the bot won’t run if it doesn’t have that server linked. In a coming update, this dependency won’t be required for gamr development. 

First, you should clone this repository. Then open it using `cd gamebot`. 

```http
git clone https://github.com/zeroclutch/gamebot.git
cd gamebot
```

Next, you’ll need to install Node.js. The latest version of Gamebot is compatible with v10 of Node.js. You should use [nvm](https://github.com/nvm-sh/nvm/blob/master/README.md) to manage multiple versions of Node. 

[Node.js v10.18.0](https://nodejs.org/en/blog/release/v10.18.0/) Recommended for Gamebot
[Node.js latest release](https://nodejs.org/en/download/) Not recommended - will run into errors

After that, you will have to create your own Discord bot account. Use [this straightforward guide by discord.py](https://discordpy.readthedocs.io/en/latest/discord.html). You should also add your bot to a server. 

Once you have your account, you’ll need to make an environment variables file so your bot can log in. Create a new file in your working directory and name it `.env`. Paste this into your `.env` file:

```bash
DISCORD_BOT_TOKEN=YOUR_TOKEN_HERE
OWNER_ID=YOUR_DISCORD_ID_HERE
PREFIX=&
```

Replace `YOUR_TOKEN_HERE` with the token you got from the Discord Developer Portal in the linked guide above. Your token should look something like `NzAwMjY2KDM4MDxdADMDNzZz.X0pgcjA.zDtrqfmQa5J-abcdefGh123Ijklmn`. 

Also, replace `YOUR_DISCORD_ID_HERE` with your Discord ID. If you don’t know how to get your ID, [see this article](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-). 

Now in your command line, you should install dependencies and run the bot. 

```bash
npm install
npm run start
```

Ta-da! You probably got an error. I’ll fix that soon. 