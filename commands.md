## Command Syntax

 - `<arg>` - A required parameter

 - `[arg]` - An optional parameter

 - `<arg1|arg2>` - Multiple parameters options

 - `<arg=value>` - Default or suggested value

 - `[-f flag]` - A optional command argument flag


## Example discord usage

For `who <kingdoms> [-l list]`

Slash: `/who kingdoms:Dawnbreak list:True`

Message: `$who Dawnbreak -l`

---

# Commands

---


## /admin dump_wiki
`No description provided`

**Arguments:**

`<pathRelative>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin importEmojis
Import all emojis from another guild

**Arguments:**

`<guild>` - [Guild](https://github.com/xdnw/Trocutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin leaveServer
`No description provided`

**Arguments:**

`<guildId>` - [long](https://github.com/xdnw/Trocutus/wiki/Arguments#long)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listExpiredGuilds
`No description provided`

**Arguments:**

`<checkMessages>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listGuildOwners
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin stop
`No description provided`

**Arguments:**

`<save>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync all_interactions
`No description provided`

**Arguments:**

`<realm>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync alliance_kingdoms
`No description provided`

**Arguments:**

`<updateMissing>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync alliances
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync fey
`No description provided`

**Arguments:**

`<realm>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`<landStart>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`<landEnd>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`<multiplier>` - [double](https://github.com/xdnw/Trocutus/wiki/Arguments#double)

> A decimal number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync interactions
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync kingdom
`No description provided`

**Arguments:**

`<realm>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`<name>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync kingdoms
`No description provided`

**Arguments:**

`<fetchNew>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`<fetchChanged>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`<fetchDeleted>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`<fetchMissingSlow>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync kingdoms_in_aa
`No description provided`

**Arguments:**

`<updateMissing>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync metrics
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync support
`No description provided`

**Arguments:**

`<realm>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`<unit>` - [MilitaryUnit](https://github.com/xdnw/Trocutus/wiki/Arguments#MilitaryUnit)

> MilitaryUnit types

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin unsetUnreachableChannels
`No description provided`

**Arguments:**

`[-f force]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /aid path optimal
`This command is public`

`No description provided`

**Arguments:**

`<sender>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`<receiver>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`<intermediaries>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms


---

## /alert login
`This command is public`

Get an alert on discord when a target logs in within the next 5 days
Useful if you want to know when they might defeat you in war or perform an attack

**Arguments:**

`<target>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[-w doNotRequireWar]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /alert opt_out enemy_alert
`This command is public`

`No description provided`

`This command has no arguments`


---

## /alliance departures
`This command is public`

List the alliance rank changes of a nation or alliance members

**Arguments:**

`<nationOrAlliance>` - [KingdomOrAlliance](https://github.com/xdnw/Trocutus/wiki/Arguments#KingdomOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[time]` - [Long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#LongTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[filter]` - [KingdomList](https://github.com/xdnw/Trocutus/wiki/Arguments#KingdomList)

> Only include these nations
> (A comma separated list of nations, alliances and filters)

`[-a ignoreInactives]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Ignore inactive nations (7 days)

`[-v ignoreVM]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Ignore nations in vacation mode

`[-m ignoreMembers]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Ignore nations currently a member of an alliance

`[-i listIds]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Attach a list of all nation ids found


---

## /alliance info
`This command is public`

`No description provided`

**Arguments:**

`<allianceInfo>` - [DBAlliance](https://github.com/xdnw/Trocutus/wiki/Arguments#DBAlliance)

> An alliance name or id


---

## /alliance treaties
`This command is public`

List the treaties of the provided alliances
Note: If you have the FORIEGN_AFFAIRS role you can view the pending treaties of your own alliance from its guild

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances


---

## /announce archive
Set the archive status of the bot's announcement

**Arguments:**

`<announcementId>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[archive]` - [Boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#Boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,MILCOM,ADMIN,FOREIGN_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /announce create
Send an announcement to multiple nations, with random variations for each receiver


**Arguments:**

`<sendTo>` - [KingdomList](https://github.com/xdnw/Trocutus/wiki/Arguments#KingdomList)

> A comma separated list of nations, alliances and filters

`<subject>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> The subject used for sending an in-game mail if a discord direct message fails
> (A single line of text)

`<announcement>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> The message you want to send
> (A single line of text)

`<replacements>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> Lines of replacement words or phrases, separated by `|` for each variation
> Add multiple lines for each replacement you want
> (A single line of text)

`[-v requiredVariation=0]` - [Integer](https://github.com/xdnw/Trocutus/wiki/Arguments#Integer)

> The required number of differences between each message
> (A whole number)

`[-r requiredDepth=0]` - [Integer](https://github.com/xdnw/Trocutus/wiki/Arguments#Integer)

> The required depth of changes from the original message
> (A whole number)

`[-s seed]` - [Long](https://github.com/xdnw/Trocutus/wiki/Arguments#Long)

> Variation seed. The same seed will produce the same variations, otherwise results are random
> (A whole number)

`[-m sendMail]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> If messages are sent in-game

`[-d sendDM]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> If messages are sent via discord direct message

`[-f force]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /announcement read
Mark an announcement by the bot as read/unread

**Arguments:**

`<realm>` - [DBRealm](https://github.com/xdnw/Trocutus/wiki/Arguments#DBRealm)

> An realm name or id

`<ann_id>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[markRead]` - [Boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#Boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /audit run
Generate an audit report of a list of nations

**Arguments:**

`<nationList>` - [KingdomList](https://github.com/xdnw/Trocutus/wiki/Arguments#KingdomList)

> Kingdoms to audit
> (A comma separated list of nations, alliances and filters)

`[audits]` - [Set&lt;AuditType&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetAuditType)

> Only perform these audits (default: all)
> (A comma separated list of audit types)

`[-u pingUser]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Ping the user on discord with their audit

`[-m mailResults]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Mail the audit to each nation in-game

`[-c postInInterviewChannels]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Post the audit in the interview channels (if exists)

`[-s skipUpdate]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Skip updating nation info from the game

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel all
List all guild channels and what members have access to each

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel can_access
List discord channels a member has access to

**Arguments:**

`<member>` - [Member](https://github.com/xdnw/Trocutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ADMIN }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel category
Set the category for a discord channel

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/Trocutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel channelDown
Move a discord channel down 1 position

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel close
Close a war room, interview or embassy discord channel

**Arguments:**

`[-f forceDelete]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,MILCOM,ECON,ECON_STAFF }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel closeInactive
Close inactive channels in a category

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/Trocutus/wiki/Arguments#Category)

> A discord category name or mention

`<age>` - [long\[Timediff\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimediff)

> Close channels older than age
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-f force]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF,INTERNAL_AFFAIRS,ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS,FOREIGN_AFFAIRS,FOREIGN_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel count
list channels

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel create
`This command is public`

Create a channel with name in a specified category and ping the specified roles upon creation.

**Arguments:**

`<channelName>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`<category>` - [Category](https://github.com/xdnw/Trocutus/wiki/Arguments#Category)

> A discord category name or mention

`[copypasta]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`[-i addInternalAffairsRole]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-m addMilcom]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-f addForeignAffairs]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-e addEcon]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-p pingRoles]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-a pingAuthor]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /channel delete
Delete a discord channel

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel members
List members who can see a discord channel

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ADMIN }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel open
Move an interview channel from the `interview-archive` category

**Arguments:**

`[category]` - [Category](https://github.com/xdnw/Trocutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel permissions
Modify the permissions for a list of nations in a channel.

**Arguments:**

`<channel>` - [TextChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#TextChannel)

> A discord guild channel name or mention

`<nations>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`<permission>` - [Permission](https://github.com/xdnw/Trocutus/wiki/Arguments#Permission)

> A discord role permission

`[-n negate]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Negate the permission

`[-r removeOthers]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Remove the permission from all other users

`[-l listChanges]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Log the changes to user permissions that are made

`[-p pingAddedUsers]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel purge
Purge a category's channels older than the time specified

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/Trocutus/wiki/Arguments#Category)

> A discord category name or mention

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel up
Move a discord channel up 1 position

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition add
Add alliances to an existing coalition
Note: Use `/coalition create` to use a nonstandard coalition

**Arguments:**

`<alliances>` - [Set&lt;KingdomOrAllianceOrGuild&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetKingdomOrAllianceOrGuild)

> A comma separated list of nations, alliances and guild ids

`<coalitionName>` - [String\[GuildCoalition\]](https://github.com/xdnw/Trocutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition create
Create a new coalition with the provided alliances

**Arguments:**

`<alliances>` - [Set&lt;KingdomOrAllianceOrGuild&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetKingdomOrAllianceOrGuild)

> A comma separated list of nations, alliances and guild ids

`<coalitionName>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition delete
Delete an entire coalition

**Arguments:**

`<coalitionName>` - [String\[GuildCoalition\]](https://github.com/xdnw/Trocutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

**Required Permissions:**

<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition list
List the bot coalitions

**Arguments:**

`[filter]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> Only list alliances or guilds containing this filter
> (A single line of text)

`[-i listIds]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> List the alliance and guild ids instead of names

`[-d ignoreDeleted]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Ignore deleted alliances

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition remove
Remove alliances to a coalition
Note: Use `/coalition delete` to delete an entire coalition

**Arguments:**

`<alliances>` - [Set&lt;KingdomOrAllianceOrGuild&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetKingdomOrAllianceOrGuild)

> A comma separated list of nations, alliances and guild ids

`<coalitionName>` - [String\[GuildCoalition\]](https://github.com/xdnw/Trocutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /copyPasta
Save or paste a stored message

**Arguments:**

`[key]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> What to name the saved message
> (A single line of text)

`[message]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`[requiredRolesAny]` - [Set&lt;Role&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetRole)

> Require roles to paste the message
> (A comma separated list of discord role names or mentions)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /credentials addApiKey
`This command is public`

Set your api and bot key for the bot

**Arguments:**

`<apiKey>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text


---

## /credentials login
Login to allow the bot to run scripts through your account
(Avoid using this if possible)

**Arguments:**

`<username>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> Your username (i.e. email) for Trounced
> (A single line of text)

`<password>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RankPermission(value: ADMIN)</summary><p>Must be registered to a nation with an in-game rank equal to or above the provided rank<br>Default: MEMBER</p></details>

---

## /credentials logout
`This command is public`

Remove your login details from the bot

`This command has no arguments`


---

## /credentials unregister
`This command is public`

Unregister a nation to a discord user

**Arguments:**

`[nation=%user%]` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[-f force]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /embassy
`This command is public`

Create an embassy channel in the embassy category

**Arguments:**

`<nation>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> The nation to create an embassy for
> (A kingdom name or id)


---

## /embed create
Generate a card which runs a command when users react to it.
Put commands inside "quotes".
Prefix a command with a #channel e.g. `"#channel /embedcommand"` to have the command output go there

Prefix the command with:`~/command` to remove the user's reaction upon use and keep the card
`_/command` to remove ALL reactions upon use and keep the card
`./command` to keep the card upon use

Example:
`/embed 'Some Title' 'My First Embed' '~/fun say Hello {nation}' '/fun say "Goodbye {nation}"'`

**Arguments:**

`<title>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`<body>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`<commands>` - [List&lt;String&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed info
Get info about a bot embed

**Arguments:**

`<message>` - [Message](https://github.com/xdnw/Trocutus/wiki/Arguments#Message)

> A discord message url

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed reactions
View a list of reactions on a message sent by or mentioning the bot

**Arguments:**

`<message>` - [Message](https://github.com/xdnw/Trocutus/wiki/Arguments#Message)

> A discord message url

`[-i useIds]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> List the ids of users who reacted

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed template targets
Raid finder discord embed template

**Arguments:**

`<realm_id>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[outputChannel]` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed update
Update a bot embed

**Arguments:**

`[-r requiredRole]` - [Roles](https://github.com/xdnw/Trocutus/wiki/Arguments#Roles)

> Roles class

`[-c color]` - [Color](https://github.com/xdnw/Trocutus/wiki/Arguments#Color)

> A color name or hex code

`[-t title]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`[-d desc]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /fey land
`This command is public`

`No description provided`

**Arguments:**

`<attack>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number


---

## /fey optimal
`This command is public`

`No description provided`

**Arguments:**

`<kingdom>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[my_score]` - [Integer](https://github.com/xdnw/Trocutus/wiki/Arguments#Integer)

> A whole number

`[my_attack]` - [Integer](https://github.com/xdnw/Trocutus/wiki/Arguments#Integer)

> A whole number

`[-u updateFey]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /fey strength
`This command is public`

`No description provided`

**Arguments:**

`<land>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number


---

## /fey top
`This command is public`

`No description provided`

**Arguments:**

`<attacker>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[my_score]` - [Integer](https://github.com/xdnw/Trocutus/wiki/Arguments#Integer)

> A whole number

`[-u updateFey]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /help command
`This command is public`

`No description provided`

**Arguments:**

`<command>` - [CommandCallable](https://github.com/xdnw/Trocutus/wiki/Arguments#CommandCallable)


---

## /interview create
`This command is public`

Create an interview channel

**Arguments:**

`<kingdom>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[user=%user%]` - [User](https://github.com/xdnw/Trocutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered


---

## /interview list
List the interview channels, by category + activity

**Arguments:**

`<filter>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`[time=1d]` - [long\[Timediff\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimediff)

> Highlight channels inactive for longer than the time specified
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mentee list_mine
List mentors and their respective mentees

**Arguments:**

`[mentees=*]` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`[timediff=2w]` - [long\[Timediff\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimediff)

> Activity requirements for mentors
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mentee set
Assign yourself as someone's mentor

**Arguments:**

`<mentee>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[-f force]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mentee unassign
Unassign a mentee from all mentors

**Arguments:**

`<mentee>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mentor list
List mentors and their respective mentees

**Arguments:**

`[mentees=*]` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`[timediff=2w]` - [long\[Timediff\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimediff)

> Activity requirements for mentors
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-a includeAudit]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Include an audit summary with the list

`[-u ignoreUnallocatedMembers]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Do NOT list members without a mentor

`[-i listIdleMentors]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> List mentors without any active mentees

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mentor set
Assign a mentor to a mentee

**Arguments:**

`<mentor>` - [User](https://github.com/xdnw/Trocutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered

`<mentee>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[-f force]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview send_message
Send a message to the interview channels of the nations specified

**Arguments:**

`<nations>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`<message>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`[-p pingMentee]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview set_category
Set the discord category for an interview channel

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/Trocutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview sort
Sort the interview channels to an audit category
An appropriate discord category must exist in the form: `interview-CATEGORY`
Allowed categories: `INACTIVE,ENTRY,RAIDS,BANK,SPIES,BUILD,COUNTERS,TEST,ARCHIVE`

**Arguments:**

`[sortCategorized=true]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Sort channels already in a category

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview sync
Force an update of all interview channels and print the results

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /joke
`This command is public`

Get a random joke from the joke file

`This command has no arguments`


---

## /kingdom bp_mana list
`No description provided`

**Arguments:**

`<kingdoms>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /kingdom bp_mana set
`This command is public`

`No description provided`

**Arguments:**

`<realm>` - [DBRealm](https://github.com/xdnw/Trocutus/wiki/Arguments#DBRealm)

> An realm name or id

`<bp>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`<mana>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number


---

## /kingdom can_i_raid
`This command is public`

Check if declaring war on a nation is allowed by the guild's Do Not Raid (DNR) settings

**Arguments:**

`<nation>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id


---

## /kingdom departures
`This command is public`

List the alliance rank changes of a nation or alliance members

**Arguments:**

`<nationOrAlliance>` - [KingdomOrAlliance](https://github.com/xdnw/Trocutus/wiki/Arguments#KingdomOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[time]` - [Long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#LongTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[filter]` - [KingdomList](https://github.com/xdnw/Trocutus/wiki/Arguments#KingdomList)

> Only include these nations
> (A comma separated list of nations, alliances and filters)

`[-a ignoreInactives]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Ignore inactive nations (7 days)

`[-v ignoreVM]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Ignore nations in vacation mode

`[-m ignoreMembers]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Ignore nations currently a member of an alliance

`[-i listIds]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Attach a list of all nation ids found


---

## /kingdom info
`This command is public`

`No description provided`

**Arguments:**

`<kingdoms>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms


---

## /kingdom me
`This command is public`

`No description provided`

`This command has no arguments`


---

## /kingdom register
`This command is public`

`No description provided`

**Arguments:**

`<kingdom>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[key]` - [UUID](https://github.com/xdnw/Trocutus/wiki/Arguments#UUID)

> Universally Unique IDentifier


---

## /kingdom set units
`No description provided`

**Arguments:**

`<nation>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`<units>` - [Map&lt;MilitaryUnit, Long&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#MapMilitaryUnit-Long)

> A comma separated list of units and their amounts

`<attack>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`<defense>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /land loot
`This command is public`

`No description provided`

**Arguments:**

`<attackerAcres>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`<defenderAcres>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number


---

## /mail command
Bulk send the result of a bot command to a list of nations

**Arguments:**

`<nations>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> Kingdoms to mail command results to
> (A comma separated list of kingdoms)

`<subject>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`<command>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> The locutus command to run
> (A single line of text)

`<body>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> Message to send along with the command result
> (A single line of text)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/Trocutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /mail send
Send in-game mail to a list of nations

**Arguments:**

`<kingdoms>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`<subject>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`<message>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

`[-f confirm]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /mail sheet
Bulk send in-game mail from a google sheet
Columns: nation, subject, body

**Arguments:**

`<sheet>` - [SpreadSheet](https://github.com/xdnw/Trocutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-f confirm]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /me
`This command is public`

`No description provided`

`This command has no arguments`


---

## /raid
`This command is public`

`No description provided`

**Arguments:**

`<realm>` - [DBRealm](https://github.com/xdnw/Trocutus/wiki/Arguments#DBRealm)

> An realm name or id

`[-att myKingdom]` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[-n numResults=15]` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[-g sortGold]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-l sortLand]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-i ignoreLosses]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-dnr ignoreDoNotRaid]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-w excludeWarUnitEstimate]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-s includeStronger]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /register
`This command is public`

`No description provided`

**Arguments:**

`<kingdom>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[key]` - [UUID](https://github.com/xdnw/Trocutus/wiki/Arguments#UUID)

> Universally Unique IDentifier


---

## /role add
`This command is public`

Add discord role to a user
See: `/self list`

**Arguments:**

`<member>` - [Member](https://github.com/xdnw/Trocutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered

`<addRole>` - [Role](https://github.com/xdnw/Trocutus/wiki/Arguments#Role)

> A discord role name or mention


---

## /role addToAllMembers
Add a discord role to all users in a server

**Arguments:**

`<role>` - [Role](https://github.com/xdnw/Trocutus/wiki/Arguments#Role)

> A discord role name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role alias remove
Remove a discord role the bot uses for command permissions

**Arguments:**

`<locutusRole>` - [Roles](https://github.com/xdnw/Trocutus/wiki/Arguments#Roles)

> Roles class

`[alliance]` - [DBAlliance](https://github.com/xdnw/Trocutus/wiki/Arguments#DBAlliance)

> Only remove a role mapping for this alliance
> (An alliance name or id)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role alias set
Set the discord roles the bot uses for command permissions

**Arguments:**

`[locutusRole]` - [Roles](https://github.com/xdnw/Trocutus/wiki/Arguments#Roles)

> Roles class

`[discordRole]` - [Role](https://github.com/xdnw/Trocutus/wiki/Arguments#Role)

> A discord role name or mention

`[alliance]` - [DBAlliance](https://github.com/xdnw/Trocutus/wiki/Arguments#DBAlliance)

> If the role mapping is only for a specific alliance (WIP)
> (An alliance name or id)

`[-r removeRole]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Remove the existing mapping instead of setting it

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /role assignable create
Allow a role to add/remove roles from users

**Arguments:**

`<requireRole>` - [Role](https://github.com/xdnw/Trocutus/wiki/Arguments#Role)

> Require this role in order to use the specified self roles
> (A discord role name or mention)

`<assignableRoles>` - [Set&lt;Role&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetRole)

> A comma separated list of discord role names or mentions

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role assignable list
`This command is public`

List the self roles that you can assign yourself via the bot

`This command has no arguments`


---

## /role assignable remove
Remove a role to a user
See: `/self list`

**Arguments:**

`<member>` - [Member](https://github.com/xdnw/Trocutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered

`<addRole>` - [Role](https://github.com/xdnw/Trocutus/wiki/Arguments#Role)

> A discord role name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF,INTERNAL_AFFAIRS,ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS,FOREIGN_AFFAIRS,FOREIGN_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role assignable unregister
Remove a role from adding/removing specified roles
(having manage roles perm on discord overrides this)

**Arguments:**

`<requireRole>` - [Role](https://github.com/xdnw/Trocutus/wiki/Arguments#Role)

> A discord role name or mention

`<assignableRoles>` - [Set&lt;Role&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetRole)

> A comma separated list of discord role names or mentions

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role auto all
Auto rank users on discord

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role auto clearAllianceRoles
Clear the bot managed roles on discord

**Arguments:**

`<type>` - [ClearRolesEnum](https://github.com/xdnw/Trocutus/wiki/Arguments#ClearRolesEnum)

> What role types do you want to remove
> (Types of users to clear roles of)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role auto clearNicks
Clear all nicknames on discord

**Arguments:**

`[undo]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Undo the last recent use of this command

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role auto user
`This command is public`

Auto rank users on discord

**Arguments:**

`<member>` - [Member](https://github.com/xdnw/Trocutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered


---

## /role has
Lists the shared servers where a user has a role.

**Arguments:**

`<user>` - [User](https://github.com/xdnw/Trocutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered

`<role>` - [Roles](https://github.com/xdnw/Trocutus/wiki/Arguments#Roles)

> Roles class

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role mask
Add or remove a role from a set of members on discord

**Arguments:**

`<members>` - [Set&lt;Member&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetMember)

> A comma separated list of discord user mentions, or if a nation name, id or url if they are registered

`<role>` - [Role](https://github.com/xdnw/Trocutus/wiki/Arguments#Role)

> A discord role name or mention

`<value>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-r toggleMaskFromOthers]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> If the role should be added or removed from all other members
> If `value` is true, the role will be removed, else added

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /say
`This command is public`

Have the bot say the provided message, with placeholders replaced.

**Arguments:**

`<msg>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text


---

## /score
`This command is public`

`No description provided`

**Arguments:**

`<score>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number


---

## /setting delete
Configure alliance or guild settings

**Arguments:**

`[key]` - [GuildSetting](https://github.com/xdnw/Trocutus/wiki/Arguments#GuildSetting)

> Bot guild settings

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /setting info
Configure any alliance or guild settings

**Arguments:**

`[key]` - [GuildSetting](https://github.com/xdnw/Trocutus/wiki/Arguments#GuildSetting)

> The setting to change or view
> (Bot guild settings)

`[value]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> The value to set the setting to
> (A single line of text)

`[-a listAll]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /setting sheets
Configure alliance or guild settings

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings delete
Configure alliance or guild settings

**Arguments:**

`[key]` - [GuildSetting](https://github.com/xdnw/Trocutus/wiki/Arguments#GuildSetting)

> Bot guild settings

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings info
Configure any alliance or guild settings

**Arguments:**

`[key]` - [GuildSetting](https://github.com/xdnw/Trocutus/wiki/Arguments#GuildSetting)

> The setting to change or view
> (Bot guild settings)

`[value]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> The value to set the setting to
> (A single line of text)

`[-a listAll]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings sheets
Configure alliance or guild settings

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_audit MEMBER_LEAVE_ALERT_CHANNEL
The channel to receive alerts when a member leaves

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_awareness_alert ENEMY_ALERT_CHANNEL
The #channel to receive alerts when an enemy nation leaves alert level

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_awareness_alert ENEMY_ALERT_CHANNEL_MODE
The mode for the enemy alert channel to determine what alerts are posted and who is pinged
Options:
- PING_STRONGER_USERS_IN_RANGE
- PING_USERS_IN_RANGE
- PING_ROLE_IN_RANGE
- PING_ROLE_ALL

**Arguments:**

`<mode>` - [EnemyAlertChannelMode](https://github.com/xdnw/Trocutus/wiki/Arguments#EnemyAlertChannelMode)

> An alert mode for the ENEMY_ALERT_CHANNEL when enemies leave alert levels

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_awareness_alert ENEMY_ALERT_FILTER
A filter for enemies to alert on when they leave alert level
Defaults to `#active_m<7200` (active in the past 5 days)

**Arguments:**

`<filter>` - [KingdomFilter](https://github.com/xdnw/Trocutus/wiki/Arguments#KingdomFilter)

> A comma separated list of filters (can include nations and alliances)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_default DELEGATE_SERVER
The guild to delegate unset settings to

**Arguments:**

`<guild>` - [Guild](https://github.com/xdnw/Trocutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_default registerAlliance
Your alliance name

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_default unregisterAlliance
Your alliance name

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_foreign_affairs DO_NOT_RAID_TOP_X
The number of top alliances to include in the Do Not Raid (DNR) list
Members are not permitted to declare on members of these alliances or their direct allies
Results in the DNR will be excluded from commands, and will alert Foreign Affairs if violated
Defaults to `0`

**Arguments:**

`<topAllianceScore>` - [Integer](https://github.com/xdnw/Trocutus/wiki/Arguments#Integer)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_foreign_affairs EMBASSY_CATEGORY
The name or id of the CATEGORY you would like embassy channels created in (for /embassy)

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/Trocutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_foreign_affairs FA_SERVER
The guild to defer coalitions to

**Arguments:**

`<guild>` - [Guild](https://github.com/xdnw/Trocutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_foreign_affairs TREATY_ALERTS
The #channel to receive alerts for treaty changes

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_game_alerts AA_ADMIN_LEAVE_ALERTS
The #channel to receive alerts when officers leave an alliance

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_game_alerts DELETION_ALERT_CHANNEL
The #channel to receive alerts when kingdoms delete

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_interview ARCHIVE_CATEGORY
The name or id of the CATEGORY you would like /channel close to move channels to

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/Trocutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_interview INTERVIEW_INFO_SPAM
The channel to receive info spam about expired interview channels

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_interview INTERVIEW_PENDING_ALERTS
The channel to receive alerts when a member requests an interview

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role ASSIGNABLE_ROLES
Map roles that can be assigned (or removed). See `/role assignable create` /role assignable unregister /role add /role assignable remove

**Arguments:**

`<value>` - [Map&lt;Role, Set&lt;Role&gt;&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#MapRole-SetRole)

> A map of a discord role to a set of roles (comma separated)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTONICK
Options: { FALSE,KINGDOM,DISCORD }
See also: /role auto clearnicks

**Arguments:**

`<mode>` - [AutoNickOption](https://github.com/xdnw/Trocutus/wiki/Arguments#AutoNickOption)

> Mode for automatically giving discord nicknames

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE
Options: { FALSE,ALL,ALLIES }
See also:
- /coalition create
- /role auto clearallianceroles
- /settings_role autorole_alliance_rank
- /settings_role autorole_top_x

**Arguments:**

`<mode>` - [AutoRoleOption](https://github.com/xdnw/Trocutus/wiki/Arguments#AutoRoleOption)

> Mode for automatically giving discord roles

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE_ALLIANCE_RANK
The ingame rank required to get an alliance role. (default: member) Options: { NONE,APPLICANT,MEMBER,ADMIN,FOUNDER }

**Arguments:**

`<allianceRank>` - [Rank](https://github.com/xdnw/Trocutus/wiki/Arguments#Rank)

> Rank class

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE_ALLY_GOV
Whether to give gov/member roles to allies (this is intended for coalition servers), `true` or `false`

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE_ALLY_ROLES
List of roles to autorole from ally servers
(this is intended for coalition servers to give gov roles to allies)

**Arguments:**

`<roles>` - [Set&lt;Roles&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetRoles)

> A comma separated list of bot Roles

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE_TOP_X
The number of top alliances to provide roles for, defaults to `0`

**Arguments:**

`<topScoreRank>` - [Integer](https://github.com/xdnw/Trocutus/wiki/Arguments#Integer)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role addAssignableRole
Map roles that can be assigned (or removed). See `/role assignable create` /role assignable unregister /role add /role assignable remove

**Arguments:**

`<role>` - [Role](https://github.com/xdnw/Trocutus/wiki/Arguments#Role)

> A discord role name or mention

`<roles>` - [Set&lt;Role&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetRole)

> A comma separated list of discord role names or mentions

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts DEFENSE_WAR_CHANNEL
The #channel to receive alerts for defensive wars

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts DEFENSIVE_SPY_CHANNEL
The #channel to receive alerts for offensive spy ops

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts ENEMY_SUPPORT_CHANNEL
The #channel to receive alerts when enemies send aid

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts HIDE_APPLICANT_WARS
Whether to hide war alerts for applicants

**Arguments:**

`<value>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts OFFENSIVE_SPY_CHANNEL
The #channel to receive alerts for offensive spy ops

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts OFFENSIVE_WAR_CHANNEL
The #channel to receive alerts for offensive wars

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/Trocutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts SHOW_ALLY_OFFENSIVE_WARS
Whether to show offensive war alerts for allies (true/false)

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheet activity
Generate a sheet of nation login activity from a nation id over a timeframe
Days represent the % of that day a nation logs in (UTC)
Numbers represent the % of that turn a nation logs in

**Arguments:**

`<nations>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`[trackTime=2w]` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/Trocutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheet allianceKingdoms
Create a google sheet of nations, grouped by alliance, with the specified columns
Prefix a column with `avg:` to force an average
Prefix a column with `total:` to force a total

**Arguments:**

`<nations>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`<columns>` - [List&lt;String&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#ListString)

> The columns to have. See: <https://github.com/xdnw/trocutus/wiki/Kingdom-Filters>
> (Multiple words or text separated by spaces)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/Trocutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-t useTotal]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Use the sum of each nation's attributes instead of the average

`[-i includeInactives]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,MILCOM,FOREIGN_AFFAIRS,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheet blitz validate
Run checks on a spy blitz sheet.
Checks that all nations are in range of their spy blitz targets and that they have no more than the provided number of offensive operations.
Add `true` for the day-change argument to double the offensive op limit

**Arguments:**

`[sheet]` - [SpreadSheet](https://github.com/xdnw/Trocutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-u allowUpdeclares]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-w allowWarAlerted]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-s allowSpellAlerted]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-a maxAttacks=1]` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[-c maxSpellCasts=1]` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[filter=*]` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> Only allow attacking these nations
> (A comma separated list of kingdoms)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheet intel
Generate a list of raidable targets to gather intel on
`<time>`- filters out nations we have loot intel on in that period
`<attackers>`- The nations to assign to do the ops (i.e. your alliance link)
`<ignore-topX>`- filter out top X alliances (e.g. due to DNR), in addition to the set `dnr` coalition

Add `-l` to remove targets with loot history
Add `-d` to list targets currently on the dnr

e.g. `/sheets_milcom intelopsheet time:10d attacker:Rose dnrtopx:25`

**Arguments:**

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<attackers>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`[dnrTopX]` - [Integer](https://github.com/xdnw/Trocutus/wiki/Arguments#Integer)

> Exclude nations in the top X alliances (or direct allies)
> (A whole number)

`[-l ignoreWithLootHistory]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> If nations with loot history are ignored

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> If the alliance Do Not Raid settings are checked

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/Trocutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheet kingdoms
A sheet of nations stats with customizable columns
See <https://github.com/xdnw/trocutus/wiki/Kingdom-Filters> for a list of placeholders

**Arguments:**

`<nations>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`<columns>` - [List&lt;String&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#ListString)

> A space separated list of columns to use in the sheet
> Can include KingdomAttribute as placeholders in columns
> All KingdomAttribute placeholders must be surrounded by {} e.g. {nation}
> (Multiple words or text separated by spaces)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/Trocutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM,ECON,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheet mail_targets
Send spy or war blitz sheets to individual nations

**Arguments:**

`[spySheet]` - [SpreadSheet](https://github.com/xdnw/Trocutus/wiki/Arguments#SpreadSheet)

> Url of the spy sheet to send
> (A google spreadsheet id or url)

`[allowedKingdoms=*]` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> What nations to send to
> (A comma separated list of kingdoms)

`[header=]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> Text to prepend to the target instructions being sent
> (A single line of text)

`[-a apiKey]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> The api key to use to send the mail
> (A single line of text)

`[-b hideDefaultBlurb]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Hide the default blurb from the message

`[-f force]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-d dm]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Send instructions as direct message on discord

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spyop
`This command is public`

`No description provided`

**Arguments:**

`<realm>` - [DBRealm](https://github.com/xdnw/Trocutus/wiki/Arguments#DBRealm)

> An realm name or id

`[-n numResults=15]` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[-a noAlliance]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-i inactive]` - [Long\[Timediff\]](https://github.com/xdnw/Trocutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-l skipSpiedAfterLogin]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-dnr ignoreDoNotRaid]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-w excludeWarUnitEstimate]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /stat alliance compare_metrics
`This command is public`

Graph an alliance metric over time for two coalitions

**Arguments:**

`<metric>` - [AllianceMetric](https://github.com/xdnw/Trocutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<coalition1>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<coalition2>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /stat alliance metrics_compare_time
`This command is public`

Graph an alliance metric over time for a coalition

**Arguments:**

`<metric>` - [AllianceMetric](https://github.com/xdnw/Trocutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /stat alliance metrics_time
`This command is public`

Graph an alliance metric over time for a coalition

**Arguments:**

`<metric>` - [AllianceMetric](https://github.com/xdnw/Trocutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<coalition>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /stat alliance ranking
`This command is public`

Rank alliances by a metric

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<metric>` - [AllianceMetric](https://github.com/xdnw/Trocutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-f uploadFile]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /stat alliance ranking_time
`This command is public`

Rank alliances by a metric over a specified time period

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<metric>` - [AllianceMetric](https://github.com/xdnw/Trocutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<timeStart>` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<timeEnd>` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-f uploadFile]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /stat kingdom attribute_score
`This command is public`

Graph the attributes of the nations of two coalitions by city count
e.g. How many nations, soldiers etc. are at each city

**Arguments:**

`<metric>` - [KingdomAttributeDouble](https://github.com/xdnw/Trocutus/wiki/Arguments#KingdomAttributeDouble)

> A numeric nation attribute. See: <https://github.com/xdnw/locutus/wiki/Kingdom-Filters>

`<coalition1>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`<coalition2>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`[-i includeInactives]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Compare the sum of each nation's attribute in the coalition instead of average


---

## /stat kingdom ranking
`This command is public`

Rank nations by an attribute

**Arguments:**

`<nations>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`<attribute>` - [KingdomAttributeDouble](https://github.com/xdnw/Trocutus/wiki/Arguments#KingdomAttributeDouble)

> A numeric nation attribute. See: <https://github.com/xdnw/locutus/wiki/Kingdom-Filters>

`[-a groupByAlliance]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Total value instead of average per nation


---

## /stat kingdom score_tier
`This command is public`

Generate a graph of nation counts by score between two coalitions

**Arguments:**

`<coalition1>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`<coalition2>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`[-i includeInactives]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /stat war attacks_time
`This command is public`

Display a graph of the number of attacks by the specified nations per day over a time period

**Arguments:**

`<inclueOffensives>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`<includeDefensives>` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[nations]` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`[cutoff]` - [Long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#LongTimestamp)

> Period of time to graph
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /stat war cost
`This command is public`

War costs between two coalitions over a time period

**Arguments:**

`<coalition1>` - [Set&lt;KingdomOrAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetKingdomOrAlliance)

> A comma separated list of nations and alliances

`<coalition2>` - [Set&lt;KingdomOrAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetKingdomOrAlliance)

> A comma separated list of nations and alliances

`<timeStart>` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[timeEnd]` - [Long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-l listWarIds]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-t showWarTypes]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-w allowedWarTypes]` - [Set&lt;AttackOrSpellType&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetAttackOrSpellType)

> A comma separated list of AttackOrSpellType types


---

## /stat war ranking
`This command is public`

Rank the number of wars between two coalitions by nation or alliance
Defaults to alliance ranking

**Arguments:**

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/Trocutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<attackers>` - [Set&lt;KingdomOrAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetKingdomOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;KingdomOrAlliance&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetKingdomOrAlliance)

> A comma separated list of nations and alliances

`[-o onlyOffensives]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Only include offensive wars in the ranking

`[-d onlyDefensives]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Only include defensive wars in the ranking

`[-n normalizePerMember]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Rank the average wars per alliance member

`[-i ignore2dInactives]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Ignore inactive nations when determining alliance member counts

`[-a rankByKingdom]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Rank by nation instead of alliance

`[-s allowedTypes]` - [Set&lt;AttackOrSpellType&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetAttackOrSpellType)

> Only rank wars with these statuses
> (A comma separated list of AttackOrSpellType types)


---

## /trorg
`This command is public`

We are the borg

**Arguments:**

`[msg]` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text


---

## /unit cost
`This command is public`

Get the cost of military units and their upkeep

**Arguments:**

`<units>` - [Map&lt;MilitaryUnit, Long&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#MapMilitaryUnit-Long)

> A comma separated list of units and their amounts

`<costFactor>` - [double](https://github.com/xdnw/Trocutus/wiki/Arguments#double)

> A decimal number


---

## /user dm
`No description provided`

**Arguments:**

`<nation>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`<message>` - [String](https://github.com/xdnw/Trocutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war counter
Get a list of nations to counter an enemy
Add `-o` to ignore nations with 5 offensive slots
Add `-w` to filter out weak attackers
Add `-a` to only list active nations (past hour)

**Arguments:**

`<target>` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[counterWith]` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> Kingdoms to counter with
> Default: This guild's alliance nations
> (A comma separated list of kingdoms)

`[-w allowWeak]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Allow countering nations weaker than the enemy

`[-a onlyActive]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Remove countering nations that are inactive (2 days)

`[-d requireDiscord]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Remove countering nations NOT registered with Trocutus

`[-p ping]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Include the discord mention of countering nations

`[-s allowSameAlliance]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

> Include counters from the same alliance as the defender

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided bot roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the this bot server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find enemy
`This command is public`

`No description provided`

**Arguments:**

`<maxAttackAlert>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`<maxSpellAlert>` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[enemies]` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms

`[-att myKingdom]` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[-n numResults=15]` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[-s includeStronger]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-w excludeWarUnitEstimate]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /war find intel
`This command is public`

`No description provided`

**Arguments:**

`<realm>` - [DBRealm](https://github.com/xdnw/Trocutus/wiki/Arguments#DBRealm)

> An realm name or id

`[-n numResults=15]` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[-a noAlliance]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-i inactive]` - [Long\[Timediff\]](https://github.com/xdnw/Trocutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-l skipSpiedAfterLogin]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-dnr ignoreDoNotRaid]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-w excludeWarUnitEstimate]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /war find raid
`This command is public`

`No description provided`

**Arguments:**

`<realm>` - [DBRealm](https://github.com/xdnw/Trocutus/wiki/Arguments#DBRealm)

> An realm name or id

`[-att myKingdom]` - [DBKingdom](https://github.com/xdnw/Trocutus/wiki/Arguments#DBKingdom)

> A kingdom name or id

`[-n numResults=15]` - [int](https://github.com/xdnw/Trocutus/wiki/Arguments#int)

> A whole number

`[-g sortGold]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-l sortLand]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-i ignoreLosses]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-dnr ignoreDoNotRaid]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-w excludeWarUnitEstimate]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)

`[-s includeStronger]` - [boolean](https://github.com/xdnw/Trocutus/wiki/Arguments#boolean)


---

## /who
`This command is public`

`No description provided`

**Arguments:**

`<kingdoms>` - [Set&lt;DBKingdom&gt;](https://github.com/xdnw/Trocutus/wiki/Arguments#SetDBKingdom)

> A comma separated list of kingdoms


---

