These are some miscellaneous commands for the bot.

## Commands

**Command:** `ping` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** None <br/>
**Description:** Responds with the ping in milliseconds. <br/>
**Expected Result:** The bot sends a message and edits it with the time it takes to read the events. <br/>

**Command:** `userinfo <optional usr>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<optional usr>` - The user to get information for. If not provided, fetches your information instead; <br/>
**Description:** Displays information on a mentioned user. If no parameters are given, displays the user's own information. <br/>
**Expected Result:** User information of the given user is shown (such as user ID, join date, discriminator, etc). <br/>

**Command:** `avatar <optional user>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<optional user>` - The user to get the avatar for. If not provided, fetches your avatar instead; <br/>
**Description:** Displays a mentioned user's avatar. If no parameters are given, displays the user's own avatar. <br/>
**Expected Result:** The given user's avatar is displayed. <br/>

**Command:** `say <message>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<message>` - The message to repeat; <br/>
**Description:** Repeats a message. <br/>
**Expected Result:** The bot repeats the given message. <br/>

**Command:** `serverinfo` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** None <br/>
**Description:** Returns information about the current server. <br/>
**Expected Result:** Server information is shown (such as server ID, creation date, owner, etc). <br/>

**Command:** `reloadconfig` <br/>
**Aliases:** None <br/>
**Preconditions:** Owner <br/>
**Parameters:** None <br/>
**Description:** Reloads the config file. <br/>
**Expected Result:** The config file is reloaded. <br/>

**Command:** `serverlist` <br/>
**Aliases:** None <br/>
**Preconditions:** Owner <br/>
**Parameters:** None <br/>
**Description:** Returns a list of servers that the bot is in. <br/>
**Expected Result:** A list of the servers that the bot is in is shown. <br/>