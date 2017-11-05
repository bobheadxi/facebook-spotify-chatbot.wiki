This bot is controlled by sending it messages. There are a number of other features as well that can be interacted with via the Facebook Messenger UI.

## Message Commands
### "help"
Returns an overview of what the bot can do, and the commands available to the user.

### "about"
Returns an overview of the Bot and links to the repository.

### "search"
Searches for a song based on text following the command.
e.g. `search coldplay` will return a list of up to 6 Coldplay songs

### "host"
Initiates a login process that will create a Playlist in the user's account. This playlist will be assigned a code that can then be given to others to make song requests.

## UI Commands
Some commands show up as buttons on message widgets when you interact with the bot.
### preview
Returns a brief 30-second preview of the song.

### request
Request that the song be added to a playlist.