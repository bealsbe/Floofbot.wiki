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

**Command:** `viewautobans` <br />
**Aliases:** None <br />
**Preconditions:** BanMembers <br />
**Parameters:** None <br />
**Description:** View the list of user IDs that will be banned when they join the server. <br />
**Expected Result:** Bot will reply with a paginated list of all user IDs that it will ban when they join. <br />

**Command:** `removeautoban <userid>` <br />
**Aliases:** None <br />
**Preconditions:** BanMembers <br />
**Parameters:** `<userid>` - The user ID that should be removed from the list; <br />
**Description:** Remove a specified user ID from the list of autobanned users. <br />
**Expected Result:** Bot will remove the specified user from the list of user IDs that would be banned when they joined the server. <br />

**Command:** `kick <user> <reason>` <br />
**Aliases:** k <br />
**Preconditions:** KickMembers <br />
**Parameters:** `<user>` - A user ID, mention, or username of the user that should be kicked; `<reason>` - The message the user wishes the bot to say; <br />
**Description:** Kick a user from the guild. <br />
**Expected Result:** Bot kicks the specified user from the guild. The bot will inform the user that they have been kicked and why. <br />

**Command:** `warn <user> <reason>` <br />
**Aliases:** w <br />
**Preconditions:** KickMembers <br />
**Parameters:** `<user>` - A user ID, mention, or username of the user that should be warned; `<reason>` - The reason for the warning; <br />
**Description:** Warn a user in the guild. <br />
**Expected Result:** Bot will record various information about the warning. This warning will be linked to the user ID in the database. The bot will reply confirming the warning has been sent and will inform the user about their warning. <br />

**Command:** `usernote <user> <reason>` <br />
**Aliases:** un <br />
**Preconditions:** KickMembers <br />
**Parameters:** `<user>` - A user ID, mention, or username of the user that should be warned; `<reason>` - The reason for the usernote; <br />
**Description:** Add a usernote for a user in the guild. <br />
**Expected Result:** Bot will record various information about the usernote. This usernote will be linked to the user ID in the database. The bot will reply confirming the usernote has been logged. <br />

**Command:** `warnlog <optional user>` <br />
**Aliases:** wl <br />
**Preconditions:** None <br />
**Parameters:** `<optional user>` - A user ID, mention, or username of the user to get warnings and notes of. Requires the KickMembers permission if viewing a user other than yourself; <br />
**Description:** View warnings and usernotes for a user in the guild. <br />
**Expected Result:** Bot will show a list of warnings, then usernotes for either the user that used the command, or the specified user. <br />

**Command:** `purge <user>` <br />
**Aliases:** p <br />
**Preconditions:** BanMembers <br />
**Parameters:** `<user>` - A user ID, mention, or username of the user that should be warned; <br />
**Description:** Purge messages from a user. <br />
**Expected Result:** The bot will search all channels in the guild and delete a set number of messages from the user in each channel. <br />

**Command:** `forgive <warning/usernote> <user>` <br />
**Aliases:** None <br />
**Preconditions:** BanMembers <br />
**Parameters:** `<warning/forgive>` - whether the user wants to forgive a warning or usernote; `<user>` - A user ID, mention, or username of the user that should be forgiven; <br />
**Description:** Forgive a warning or a usernote. <br />
**Expected Result:** The bot will provide the user with a list of usernotes and warning for the specified user that can be forgiven. The user will be able to specify which warning or usernote to forgive and this will be updated in the database.<br />

**Command:** `unforgive <warning/usernote> <user>` <br />
**Aliases:** None <br />
**Preconditions:** BanMembers <br />
**Parameters:** `<warning/forgive>` - whether the user wants to unforgive a warning or usernote; `<user>` - A user ID, mention, or username of the user that should be unforgiven; <br />
**Description:** Unforgive a warning or a usernote. <br />
**Expected Result:** The bot will provide the user with a list of usernotes and warning for the specified user that can be unforgiven. The user will be able to specify which warning or usernote to unforgive and this will be updated in the database.<br />

**Command:** `mute <user> <duration>` <br />
**Aliases:** None <br />
**Preconditions:** ManageMessages <br />
**Parameters:** `<user>` - A user ID, mention, or username of the user that should be muted; `<duration>` - The duration of the mute. Either: s (seconds); m (minutes); h (hours) and d (days). For example, `2h30m` mutes a user for 2 hours and 30 minutes.<br />
**Description:** Mute a user. <br />
**Expected Result:** The bot will add a previously designed role to a user and will notify the user when they are muted and when they are automatically unmuted. If no muted role exists, the bot will create one.<br />

**Command:** `unmute <user>` <br />
**Aliases:** None <br />
**Preconditions:** ManageMessages <br />
**Parameters:** `<user>` - A user ID, mention, or username of the user that should be muted; <br />
**Description:** Mute a user. <br />
**Expected Result:** The bot will remove a previously designed role to a user and will notify the user when they are unmuted.<br />

**Command:** `lock` <br />
**Aliases:** None <br />
**Preconditions:** ManageMessages <br />
**Parameters:** None <br />
**Description:** Lock a channel. <br />
**Expected Result:** The bot will remove every role's `SendMessages` permissions for that channel.<br />

**Command:** `unlock` <br />
**Aliases:** None <br />
**Preconditions:** ManageMessages <br />
**Parameters:** None <br />
**Description:** Unlock a channel. <br />
**Expected Result:** The bot will restore every role's `SendMessages` permissions for that channel..<br />