These commands send messages to moderators, or configure how modmail notifications work.

## Command group

**Group:** `modmailconfig` <br/>
**Aliases:** None <br/>
**Preconditions:** Administrator <br/>
**Required Context:** None <br/>

## Commands

**Command:** `modmail <content>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<content>` - The message to send to moderators; <br/>
**Description:** Send a message directly to the server's moderators. <br/>
**Expected Result:** The moderators are notified with your message. The bot will let you know if the message was sent successfully. <br/>

**Command:** `modmailconfig channel <optional channel>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<optional channel>` - The channel to use for mod alerts. If not provided, this command will use the current channel; <br/>
**Description:** Sets the channel for the modmail notifications. <br/>
**Expected Result:** Mod alerts are now sent to the specified channel. <br/>

**Command:** `modmailconfig toggle` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** None <br/>
**Description:** Toggles the modmail module. <br/>
**Expected Result:** Modmail is now enabled or disabled. <br/>

**Command:** `modmailconfig modrole <roleName>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<roleName>` - The role that will be pinged when modmail is received; <br/>
**Description:** A role to ping when modmail is received. <br/>
**Expected Result:** The given role will be pinged when modmail is received. <br/>