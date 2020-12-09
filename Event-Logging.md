These commands configure event logging (such as name changes, message deletions, etc).

## Command group

**Group:** `logger` <br/>
**Aliases:** None <br/>
**Preconditions:** Administrator <br/>
**Required Context:** Guild <br/>

## Commands

**Command:** `logger setchannel <channelType> <optional channel>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<channelType>` - The event to start sending notifications for. See list of channel types in the section below; `<optional channel>` - The channel to receive the specified event. If not provided, uses the current channel; <br/>
**Description:** Configures the given channel to receive event logs of the specified event. <br/>
**Expected Result:** The bot now sends the specified event messages to the given channel. <br/>

**Command:** `logger unsetchannel <channelType>` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Parameters:** `<channelType>` - The event to stop sending notifications for. See list of channel types in the section below; <br/>
**Description:** Configures the given channel to stop receiving event logs of the specified event. <br/>
**Expected Result:** The bot no longer sends the specified event messages to the given channel. <br/>

**Command:** `logger toggle` <br/>
**Aliases:** None <br/>
**Preconditions:** None <br/>
**Description:** Enables or disables the logger <br/>
**Expected Result:** The bot either now responds to log events, or stops responding to them. <br/>

### Channel Types
* `MessageUpdatedChannel`
* `MessageDeletedChannel`
* `UserBannedChannel`
* `UserUnbannedChannel`
* `UserJoinedChannel`
* `UserLeftChannel`
* `MemberUpdatesChannel`
* `UserKickedChannel`
* `UserMutedChannel`
* `UserUnmutedChannel`