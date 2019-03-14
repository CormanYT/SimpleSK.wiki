# Basic Utility Expressions (and Conditions)

These are basic conditions and expressions which don't depend on each other, and aren't related (with the exception of expressions that depend on the same plugin type.)

These ones might be the most helpful expressions, but they are the most basic ones.

## Last Damager Of Entity
**Usage:** last (damager/attacker) [of] <entity>

**Description:** Returns the last entity to attack or damage another entity.

**Example:**

![](https://i.imgur.com/2CKnoqk.jpg)

## List as a String
**Usage:** <list of text> as [a] (text/string)

**Description:** Returns a string, the list with all values put into one string split by nothing.

**Example:**

![](https://i.imgur.com/cAAe0Rz.jpg)

## Line Number Of Item
**Usage:** line <integer> (of/from/in/at) <item>

**Description:** Get the line number of lore of any item.

**Example:**

![](https://i.imgur.com/FADflpo.jpg)

## Lowercase Text From Number To Number
**Usage:** lowercase <text> (from/between/at) <integer> [and/to] <integer>

**Description:** Return a string but with certain characters in lowercase.

**Example:**

![](https://i.imgur.com/ku6Qd72.jpg)

##Capitalize Text From Number To Number
**Usage:** capitalize <text> (from/between/at) <integer> [and/to] <integer>

**Description:** Return a string but with certain characters capitalized.

**Example:**

![](https://i.imgur.com/v7APx5L.jpg)

## From Number To Number In List
**Usage:** (from/between) <integer> [to/and] <integer> (in/at/of) [list] <list>

**Description:** Will get certain items of a list and return it at a list from the first integer to the second one.

**Example:** 

![](https://i.imgur.com/5FpaAJH.jpg)

## List Sorted From Greatest To Least
**Usage:** <list of numbers> sorted [by/with/using/from] (greatest to least/least to greatest)

**Description:** Sort a list of numbers from either greatest to least, or least to greatest.

**Example:**

![](https://i.imgur.com/LVHAFqS.jpg)

## Entity Is In Region String
**Usage:** <entity> <is/isn't> (in/at/inside [of]) region <text>

**Requires:** Region Plugin E.C: WorldGuard

**Description:** Check if an entity is inside of a region

**Example:**

![](https://i.imgur.com/sUxDGZ9.jpg)

## Group Text Exists

**Usage:** group <text> exists

**Requires:** Permission Plugin E.C: LuckPerms or PermissionsEx

**Description:** Check if a group or rank exists.

![](https://i.imgur.com/P81c7yk.jpg)

## Regions of Entity

**Usage:** region[s] of <entity> OR <entity>'s regions

**Requires:** Region Plugin E.C: WorldGuard

**Description:** Get all regions that an entity is in.

![](https://i.imgur.com/Ypul49i.jpg)

## Last Command Of Player

**Usage:** last (command/cmd) of <player>

**Description:** Get the last full command of a player.

![](https://i.imgur.com/u2vcnJw.jpg)

## All Of Entity's Kills On Type Entity Type

**Usage:** [all of] <entity>'s kills of [type] <entity type>

**Description:** Get the number of person of an entity type killed by a certain entity

![](https://i.imgur.com/ATUqxIn.jpg)

## All Of Entity's Deaths By Type Entity Type

**Usage:** [all of] <entity>'s deaths by [type] <entity type>

**Description:** Get the number of person of an entity type killed by a certain entity

![](https://i.imgur.com/RJGFXJE.jpg)

# Entity Tags

These are tags which store data inside of an entity. These are deleted on the death/respawn of any entity.

## All Of Entity's Tags

**Usage:** [all [of]] <entity>'s tags OR [all] tags of <entity>

**Description:** Get all of the values of the tags of an entity.

## Tag String Of Entity

**Usage:** tag <string> of <entity>

**Description:** Get a certain string of an entity.

## Set Tag String Of Entity To String

**Usage:** set tag <string> of <entity> to <string or integer>

**Description:** Set a certain tag of an entity to either a string, or an integer.

## Increase Tag String Of Entity By Number

**Usage:** increase tag <text> of <entity> by <number>

**Description:** Increase a certain tag by a certain number.

## Remove Number From Tag String Of Entity

**Usage:** remove <number> from tag <text> of <entity>

**Description:** Decrease a tag of an entity by a number.

## Delete Tag String Of Entity

**Usage:** delete tag <string> of <entity>

**Description:** Completely delete a certain tag of an entity.

# Cooldowns

These are cooldowns which can be started for a timespan, forcefully ended, and you can find the timespan of when it will end.

## Force End Cooldown Text

## Start Cooldown Text For Timespan

## Cooldown Text Exists

## Time Until Cooldown Text Expires

## Active Cooldowns