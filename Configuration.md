# **This page is a work in progress.**

This page explains what all of the bits of the configuration file do.

The main configuration file can be found at [this link](https://github.com/PyvesB/AntiWorldFly/blob/master/src/main/resources/config.yml)

# Index
### General settings
* [`antiFlyWorlds`](https://github.com/PyvesB/AntiWorldFly/wiki/Configuration#antiflyworlds)
* [`otherBlockedCommands`](https://github.com/PyvesB/AntiWorldFly/wiki/Configuration#otherblockedcommands)
* [`elytraDisabled`](https://github.com/PyvesB/AntiWorldFly/wiki/Configuration#elytradisabled)
* [`chatMessage`](https://github.com/PyvesB/AntiWorldFly/wiki/Configuration#chatmessage)
* [`titleMessage`](https://github.com/PyvesB/AntiWorldFly/wiki/Configuration#titlemessage)
* [`antiFlyCreative`]()
* [`notifyNotFlying`]()
* [`toggleFlyingInNonBlockedWorlds`]()
* [`icon`]()
* [`languageFileName`]()
* [`checkForUpdate`]()

***

### `antiFlyWorlds`
Controls which worlds flight is blocked in.

***

### `otherBlockedCommands`
Commands to block other than /fly, /efly, and /essentials:fly

**Example:** `/tpa` 

***

### `elytraDisabled`
Controls whether the elytra should be disabled in blocked worlds. Only applies to versions >1.9

true = disabled

***

### `chatMessage`
Enables or disables chat messages when joining a world.

***

### `titleMessage`
Enable or disable title screen messages when joining a world. 

**Disable if running Minecraft 1.7.**

***