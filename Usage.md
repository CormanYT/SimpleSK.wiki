# Basic Utility Expressions (and Conditions)

These are basic conditions and expressions which don't depend on each other, and aren't related (with the exception of expressions that depend on the same plugin type.)

These ones might be the most helpful expressions, but they are the most basic ones.

### Last Damager Of Entity
**Usage:** last (damager/attacker) [of] ENTITY

**Description:** Returns the last entity to attack or damage another entity.

**Example:**

![](https://i.imgur.com/2CKnoqk.jpg)

### List as a String
**Usage:** LIST OF TEXT as [a] (text/string)

**Description:** Returns a string, the list with all values put into one string split by nothing.

**Example:**

![](https://i.imgur.com/cAAe0Rz.jpg)

### Line Number Of Item
**Usage:** line INTEGER (of/from/in/at) ITEM

**Description:** Get the line number of lore of any item.

**Example:**

![](https://i.imgur.com/FADflpo.jpg)

### Lowercase Text From Number To Number
**Usage:** lowercase TEXT (from/between/at) INTEGER [and/to] INTEGER

**Description:** Return a string but with certain characters in lowercase.

**Example:**

![](https://i.imgur.com/ku6Qd72.jpg)

###Capitalize Text From Number To Number
**Usage:** capitalize TEXT (from/between/at) INTEGER [and/to] INTEGER

**Description:** Return a string but with certain characters capitalized.

**Example:**

![](https://i.imgur.com/v7APx5L.jpg)

### From Number To Number In List
**Usage:** (from/between) INTEGER [to/and] INTEGER (in/at/of) [list] LIST

**Description:** Will get certain items of a list and return it at a list from the first integer to the second one.

**Example:** 

![](https://i.imgur.com/5FpaAJH.jpg)

### List Sorted From Greatest To Least
**Usage:** LIST OF NUMBERS sorted [by/with/using/from] (greatest to least/least to greatest)

**Description:** Sort a list of numbers from either greatest to least, or least to greatest.

**Example:**

![](https://i.imgur.com/LVHAFqS.jpg)

### Entity Is In Region String
**Usage:** ENTITY <is/isn't> (in/at/inside [of]) region TEXT

**Requires:** Region Plugin E.C: WorldGuard

**Description:** Check if an entity is inside of a region

**Example:**

![](https://i.imgur.com/sUxDGZ9.jpg)

### Group Text Exists

**Usage:** group TEXT exists

**Requires:** Permission Plugin E.C: LuckPerms or PermissionsEx

**Description:** Check if a group or rank exists.

![](https://i.imgur.com/P81c7yk.jpg)

### Regions of Entity

**Usage:** region[s] of ENTITY OR ENTITY's regions

**Requires:** Region Plugin E.C: WorldGuard

**Description:** Get all regions that an entity is in.

![](https://i.imgur.com/Ypul49i.jpg)

### Last Command Of PLAYER

**Usage:** last (command/cmd) of PLAYER

**Description:** Get the last full command of a PLAYER.

![](https://i.imgur.com/u2vcnJw.jpg)

### All Of Entity's Kills On Type Entity Type

**Usage:** [all of] ENTITY's kills of [type] ENTITY TYPE

**Description:** Get the number of person of an entity type killed by a certain entity

![](https://i.imgur.com/ATUqxIn.jpg)

### All Of Entity's Deaths By Type Entity Type

**Usage:** [all of] ENTITY's deaths by [type] ENTITY TYPE

**Description:** Get the number of person of an entity type killed by a certain entity

![](https://i.imgur.com/RJGFXJE.jpg)

# Entity Tags

These are tags which store data inside of an entity. These are deleted on the death/respawn of any entity.

### All Of Entity's Tags

**Usage:** [all [of]] ENTITY's tags OR [all] tags of ENTITY

**Description:** Get all of the values of the tags of an entity.

**Example:** 

![](https://i.imgur.com/p65ILmW.jpg)

### Tag Name Of Entity

**Usage:** tag NAME of ENTITY

**Description:** Get a certain tag of an entity.

**Example:**

![](https://i.imgur.com/w1YUejN.jpg)

### Set Tag NAME Of Entity To TEXT

**Usage:** set tag NAME of ENTITY to TEXT OR INTEGER

**Description:** Set a certain tag of an entity to either a text, or an integer.

**Example:**

![](https://i.imgur.com/my2VJ57.jpg)

### Increase Tag Name Of Entity By Number

**Usage:** increase tag NAME of ENTITY by NUMBER

**Description:** Increase a certain tag by a certain number.

**Example:**

![](https://i.imgur.com/44WrXCG.jpg)

### Remove Number From Tag NAME Of Entity

**Usage:** remove number from tag TEXT of ENTITY

**Description:** Decrease a tag of an entity by a number.

**Example:**

![](https://i.imgur.com/2m1Cqb6.jpg)

### Delete Tag NAME Of Entity

**Usage:** delete tag NAME of ENTITY

**Description:** Completely delete a certain tag of an entity.

**Example:**

![](https://i.imgur.com/hlEwgpq.jpg)

# Cooldowns

These are cooldowns which can be started for a timespan, forcefully ended, and you can find the timespan of when it will end.

### Force End Cooldown Name

**Usage:** [force] end cooldown NAME 

**Description:** Forcefully end a cooldown.

### Start Cooldown Name For Timespan

**Usage:**  start cooldown NAME for TIMESPAN

**Description:** Start a cooldown by a certain name for a certain amount of time

### Cooldown Name Exists

**Usage:** cooldown NAME [exists]

**Description:** Check if a cooldown exists. True if it exists, false if it doesn't.

### Time Until Cooldown Name Expires

**Usage:** time until [cooldown] NAME (expires/ends) 

**Description:** Get the timespan of how long until a cooldown will end. 

### Active Cooldowns

**Usage:** (active/existing) cooldowns

**Description:** Get the names of every active cooldown.