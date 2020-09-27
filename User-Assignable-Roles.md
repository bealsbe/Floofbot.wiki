These commands allow users to assign and remove roles for themselves.

## Command group
**Command:** `iamconfig` <br/>
**Aliases:** None <br/>
**Preconditions:** Administrator <br/>
**Required Context:** None <br/>

## Commands

**Command:** `iam <roleName>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<roleName>` - The name of the role to add; <br/>
**Description:** Join a role. <br/>
**Expected Result:** You are given the specified joinable role. <br/>

**Command:** `iamnot <roleName>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<roleName>` - The name of the role to remove; <br/>
**Description:** Remove a role. <br/>
**Expected Result:** You no longer have the specified joinable role. <br/>

**Command:** `iamconfig add <roleName>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<roleName>` - The name of the role; <br/>
**Description:** Configure a role as joinable. <br/>
**Expected Result:** The specified role is now joinable by using the iam/iamnot commands. <br/>

**Command:** `iamconfig remove <roleName>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<roleName>` - The name of the role; <br/>
**Description:** Configure a role to no longer be joinable. <br/>
**Expected Result:** The specified role is no longer joinable by using the iam/iamnot commands. <br/>