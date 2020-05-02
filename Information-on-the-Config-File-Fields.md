## The Prefix and Token fields

The `Prefix` and `Token` fields are relatively straightforward.  
For example, if `Prefix` is set to `.`, then the commands are in the form of `.[commandName]`.  
Meanwhile, the `Token` is a valid Discord bot token. To get one, see https://discordapp.com/developers/applications or https://www.writebots.com/discord-bot-token/. 

**Reminder:** Never share your Discord Bot Token with anyone.

## The Activity fields

The Activity fields are for the bot's custom status. For example, the status could be "Playing 🦉 Simulator".

For the available `Types`, see https://github.com/discord-net/Discord.Net/blob/dev/src/Discord.Net.Core/Entities/Activities/ActivityType.cs.  
For the available `Flags`, see https://github.com/discord-net/Discord.Net/blob/dev/src/Discord.Net.Core/Entities/Activities/ActivityProperties.cs.  
For more information on the Activity fields in general, see https://github.com/discord-net/Discord.Net/blob/dev/src/Discord.Net.Core/Entities/Activities/IActivity.cs.