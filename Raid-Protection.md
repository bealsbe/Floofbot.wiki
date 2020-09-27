These commands allow the administrators of the server to config the automatic raid protection and the raid protection service.

## Command group

**Command:** `raidconfig` <br/>
**Aliases:** None <br/>
**Preconditions:** Administrator <br/>
**Required Context:** None <br/>

## Commands

**Command:** `modchannel <channel>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<channel>` - The channel you wish to send raid alerts to; <br/>
**Description:** OPTIONAL: set a moderator channel to send potential raid alerts to. <br/>
**Expected Result:** The bot will update the database with this channel. If no argument is provided, the context channel is used. Whenever a potential raid is detected, a message is sent to this channel. <br/>

**Command:** `modrole <role>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<role>` - The role you wish to ping for raid alerts; <br/>
**Description:** OPTIONAL: set a moderator role to ping when a potential raid is detected. <br/>
**Expected Result:** The bot will update the database with this role. If no argument is provided, no role is pinged. Whenever a potential raid is detected, this role will be pinged in a message informing them of a potential raid. <br/>

**Command:** `mutedrole <role>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<role>` - The role you wish to add to users when they break the rules; <br/>
**Description:** OPTIONAL: set a role to add to a user when they have triggered the raid protection too many times. <br/>
**Expected Result:** This is an alternative to banning users. When they trigger the raid protection too many times, they are muted in the server by adding this role. <br/>

**Command:** `exceptionsrole <role>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<role>` - The role you wish to immune to the raid protection; <br/>
**Description:** OPTIONAL: set a role that is immune to the effects of raid protection. <br/>
**Expected Result:** The bot should ignore messages from this user and take no action if they breach the rules of the raid protection. <br/>

**Command:** `toggle` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** None <br/>
**Description:** Toggle the status of the raid protection system. <br/>
**Expected Result:** Using this command should flip the state of the raid protection system in the database and inform the user about its new state. <br/>

**Command:** `togglebans` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** None <br/>
**Description:** Toggle whether users should be banned or muted if they trigger the raid protection too many times. <br/>
**Expected Result:** Using this command should flip the state between banning and muting users in the database and inform the user about its new state. <br/>