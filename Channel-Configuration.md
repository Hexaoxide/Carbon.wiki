Here you will find channel configuration instructions and guidelines for the Carbon `global.conf` and other channel configs. The default global channel config itself can be found [here](global.conf).

## Formatting

The style for channel formatting is MiniMessage, see [formatting](Basic-configuration#Formatting) section for more info. PlaceholderAPI placeholders (surrounded by `%`) are permitted if you have PlaceholderAPI installed.
A common thing is to add the luckperms prefix & suffix to the default format. It then becames ``<luckperms_prefix> <display_name> <luckperms_suffix>: <message>`` (MiniMessage) or ``%luckperms_prefix% %display_name% %luckperms_suffix%: <message>`` (Papi)

## Overview

This section will describe each of the main sections of a channel's configuration file.

### `key`

This setting will be used internally and in other configs ([like here](Basic-Configuration#default-channel)) to identify the channel. It is good practice to name them following the default naming scheme, `carbon:<channelname>` as it will ensure seamless functionality.

### `format`

This section is divided into 2, `basic` and `locales`:
- `basic` - Allows you to set the various kinds of formats of a channel. They are:
	- `default_format` - Applies to everyone. Main format of channel. Visible to players.
    - `console` -  Applies to console log messages.
    - `discord` - Format is what's shown to supported Discord integrations.
	- `<group>` - Allows you to set formats for different permission groups.
	
###### Example
```hocon
format {
	basic {
		default_format="<<username>> <message>"
		vip="[VIP] <<username>> <message>"
		admin="<white>[</white>Prefix<white>]</white> <display_name><white>: <message></white>"
		discord="<message>"
	}
}
```
- `locales` - Per language chat formats. Leave section empty if you don't want to use this feature. Each locale section can be configured in the same way as the above 'basic' section. Will fall back to the 'basic' section if no format was found for the player's locale. Locale files (with their locale keys) can be seen [here](https://github.com/Hexaoxide/Carbon/tree/trunk/common/src/main/resources/locale).

###### Example
```hocon
format {
	locales {
		"en_US" {
			default_format="<<username>> <message>"
			vip="[VIP] <<username>> <message>"
			admin="<white>[</white>Prefix<white>]</white> <display_name><white>: <message></white>"
			discord="<message>"
			}
		}
	}
```
### `quick-prefix`

This setting allows a message prefix to be set for users to send a message to this channel without switching the channel they are in. For example, you could set this to `!` for a staff channel and any message beginning with "!" would be sent to that channel.

### `should-register-commands`

This setting determines a bit of internal functionality and should be left true unless you know why you need to set it to false, and what it will do.

### `command-aliases`

This section allows you to list aliases for the command to use this channel. By default, it is simply the channel's name.

###### Example
```hocon
command-aliases=[
  team,
  group
]
```
### `radius`

The distance in blocks players must be within to see each other's messages. A value of '-1' disables this feature completely. A value of '0' requires that both players are in the same world. On velocity, '0' requires that both players are in the same server.

### `empty-radius-recipients-message`

If true, players will be able to see if they're not sending messages to anyone because they're out of range from the radius.

### `cooldowns`

Dynamically created hashmap of players and their current cooldown. Do not edit manually.

### `cooldown`

Cooldown between sending messages in a channel, measured in milliseconds. Set to -1 to disable completely.

### `cross-server`

Whether this channel's messages should be sent cross-server.