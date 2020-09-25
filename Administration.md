The administration module contains all commands related to the administrating and moderation of the discord guild.

## Commands

**Command:** `ban <user> <message>` <br />
**Aliases:** b <br />
**Preconditions:** BanMembers <br />
**Parameters:** `<user>` - A user ID, mention, or username of the user that should be banned; `<message>` - The message the user wishes the bot to say; <br />
**Description:** Ban a user from the guild. <br />
**Expected Result:** Bot bans the specified user from the server and if they are not in the guild, will queue them up to be banned when they join the guild. The bot will inform the user that they have been banned and why. <br />

**Command:** `pruneban <user> <DaysToPrune> <message>` <br />
**Aliases:** pb <br />
**Preconditions:** BanMembers <br />
**Parameters:** `<user>` - A user ID, mention, or username of the user that should be banned; `<DaysToPrune>` - The number of days in which a user's messages will be deleted; `<message>` - The message the user wishes the bot to say; <br />
**Description:** Ban a user from the guild and prunes their messages. <br />
**Expected Result:** Bot bans the specified user from the server and if they are not in the guild, will queue them up to be banned when they join the guild. The bot will delete their messages and inform the user that they have been banned and the reason. <br />
