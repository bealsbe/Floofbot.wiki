These commands create and display macros of text or images, known as tags.

## Command group
**Command:** `tag` <br/>
**Aliases:** None <br/>
**Preconditions:** AttachFiles <br/>
**Required Context:** Guild <br/>

## Commands

**Command:** `tag <tagName>` <br/>
**Aliases:** None <br/>
**Preconditions:** AttachFiles <br/>
**Parameters:** `<tagName>` - Name of the tag to show; <br/>
**Description:** Displays a tag. <br/>
**Expected Result:** The specified tag is shown. <br/>

**Command:** `tag add <tagName> <content>` <br/>
**Aliases:** None <br/>
**Preconditions:** AttachFiles <br/>
**Parameters:** `<tagName>` - The name of the tag to create; `<content>` - The content of the tag; <br/>
**Description:** Adds a tag to the server. <br/>
**Expected Result:** A new tag is added to the server. <br/>

**Command:** `tag update <tagName> <content>` <br/>
**Aliases:** None <br/>
**Preconditions:** AttachFiles <br/>
**Parameters:** `<tagName>` - The name of the tag to update; `<content>` - The new content of the tag; <br/>
**Description:** Adds a tag to the server. <br/>
**Expected Result:** A new tag is added to the server. <br/>

**Command:** `tag list <optional keywords>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<optiona keywords>` - Keywords to use; <br/>
**Description:** Lists all tags on the server, optionally filtering by keywords. <br/>
**Expected Result:** A list of optionally filtered tags is shown. <br/>

**Command:** `tag remove <tagName>` <br/>
**Aliases:** None <br/>
**Preconditions:** AttachFiles <br/>
**Parameters:** `<tagName>` - The name of the tag to remove; <br/>
**Description:** Removes a tag from the server. <br/>
**Expected Result:** The specified tag is removed from the server. <br/>

**Command:** `tag requireadmin <requireAdmin>` <br/>
**Aliases:** None <br/>
**Preconditions:** Administrator <br/>
**Parameters:** `<requireAdmin>` - A "true" or "false" value; <br/>
**Description:** Set a server to require admin roles for adding or removing tags. <br/>
**Expected Result:** Either tags can now be added by anybody, or just administrators. <br/>
