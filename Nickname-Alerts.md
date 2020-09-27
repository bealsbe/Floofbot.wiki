These commands allow the administrators of a server to configure where alerts of inappropriate nicknames should be sent to.

## Command group
**Command:** `nicknamealert` <br/>
**Aliases:** None <br/>
**Preconditions:** Administrator <br/>
**Required Context:** None <br/>

## Commands

**Command:** `setchannel <channel>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<channel>` - The channel you wish to send nickname alerts to; <br/>
**Description:** Set the channel that the bot will send alerts to when an inappropriate nickname is detected. <br/>
**Expected Result:** When a user is detected to have a nickname containing a filtered word, an embed alert will be sent to this channel asking for which action to take. <br/>

**Command:** `toggle` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** None <br/>
**Description:** Toggle the status of the nickname alert system. <br/>
**Expected Result:** Using this command should flip the state of the alert system in the database and inform the user about its new state. <br/>