Welcome to the randi wiki!

# What is randi?
### randi (yes, lowercase r pls) is a Discord bot which posts xkcd comics.

## How does randi work?
randi uses _bleeding edge technology_ to create an index of the currently
published xkcd comics. This index is then searched upon users' requests.

The whole application consist of three parts:
* **Client**: Connects to discord and interact with users. The two other parts make sure this one works smoothly.
* **Transcript(or)**: Parses html pages from [explainxkcd.com](http://www.explainxkcd.com/wiki/index.php/Main_Page) to retrieve the transcript, the alt text, the title and the image link for each comic.
* **Index(or)**: Generate an index based on the data retrieved by the
  transcriptor.

## How to
### Server owner/admin
Adding randi to your server is no different from adding any other bot to a
server. Although you're free to give randi any permissions you want, we recommend these ones:

Required | Recommended
---------|------------
Read Messages | Manage Messages
Send Messages | Add Reactions
Embed Links | Use External Emojis
Attach Files |
Read Message History |

The bot's ID is **324222273282375680** or for lazy people follow this [link](https://discordapp.com/oauth2/authorize?client_id=324222273282375680&scope=bot&permissions=388288) directly.

Can the bot be used to spam your server? Yes.
Is it my fault? No.
Who's fault is it then? Yours.

### Discord User
Use the `@xkcd --help` command in any channel where the bot is authorized to
talk. It will answer with an help message explaining the commands available and
their usage.

It is important to report any bug and/or improvement to the development server
by using the `--report` command.

It is also important to realise that randi is not DuckDuckGo or any other modern
search engine. The results are based purely on how often eah word of your query
appears in each comic.

### Bot Devs
randi is Open Source. You can clone it, fork it, copy it and of course use it
freely and in any way you want that doesn't infringe the license.

You can contribute to randi by taking one of the current issues and solving it
or creating an issue yourself. You can also join the [development server](https://discord.gg/rwjq3Mh). You can help. It does not matter if you know programming or not. You can help. Visit the issue list, the project list and the milestone list to find out where the bot's development is headed.

### Contributors
1. [Idelelis](https://github.com/ldelelis)
2. [Evalelynn](https://github.com/Evalelynn)
3. [mlposey](https://github.com/mlposey)
4. [unit-00](https://github.com/unit-00)
