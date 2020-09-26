These commands allow the administrators of a server to specify a channel where fatal bot errors will be forwarded to.

## Command group

**Group:** `errorloggingconfig` <br/>
**Aliases:** None <br/>
**Preconditions:** Administrator <br/>
**Required Context:** Guild <br/>

## Commands

**Command:** `channel <channel>` <br />
**Aliases:** None <br />
**Preconditions:** Administrator<br />
**Parameters:** `<channel>` -  The channel that fatal error notifications will be sent to. If not specified, the channel the user sends the command in is used;<br />
**Description:** Set a channel where bot fatal errors will be logged. <br />
**Expected Result:** If a fatal error has occurred in the command handler, the bot will send an embed message to this channel detailing the error.<br />

**Command:** `toggle` <br />
**Aliases:** None <br />
**Preconditions:** Administrator<br />
**Parameters:** None <br />
**Description:** Toggles the fatal error logger. <br />
**Expected Result:** The bot will only send fatal errors if it has been enabled. This toggle command allows the user to change the status of the logger..<br />