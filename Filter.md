These commands enable word/phrase filtering and which channels are monitored.

## Command group

**Group:** `filter` <br/>
**Aliases:** f <br/>
**Preconditions:** BanMembers <br/>
**Required Context:** Guild <br/>

## Commands

**Command:** `filter toggle <toggleType>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<toggleType>` - Either 'channel' or 'server'; <br/>
**Description:** Toggles the server/channel-level word filter. <br/>
**Expected Result:** Toggles filtering in either the current channel or server. <br/>

**Command:** `filter add <word>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<word>` - The word or phrase to filter. If there are spaces, use double quotes; <br/>
**Description:** Adds a new filtered word. <br/>
**Expected Result:** The given word or phrase is now filtered. <br/>

**Command:** `filter remove <word>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<word>` - The word or phrase to remove from the filter. If there are spaces, use double quotes; <br/>
**Description:** Removes a word from the filter. <br/>
**Expected Result:** The given word or phrase is no longer filtered. <br/>

**Command:** `filter list` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** None <br/>
**Description:** Lists all filtered words. <br/>
**Expected Result:** All filtered words are listed. <br/>