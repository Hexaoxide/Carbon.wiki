# Commands

The following is a list of commands offered by the plugin, and their function.

Command | Aliases | Permission | Description
--- | --- | --- | ---
`/clearchat` | `/cc`, `/chatclear` | `carbon.clearchat.clear` | Clears the chat for all players except those with `carbon.chearchat.exempt`.
`/join <channel>` | None | `carbon.join` | Joins available channels.
`/leave <channel>` | None | `carbon.leave` | Leaves joined channels.
`/ignore <player>` | `/block` | `carbon.ignore` | Hides all chat messages and whispers from the specified player.
`/unignore <player>` | `/unblock` | `carbon.ignore.unignore` | Removes a player from the sender's ignore list. You can also use their UUID instead of their name by adding the --uuid or -u flag before UUID.
`/ignorelist <page>` | `/listignores` | `carbon.ignore` | Shows list of ignored users.
`/spy` | None | `carbon.spy` | Allows a player to view all private and channel messages they otherwise wouldn't see.
`/mute <player>` | None | `carbon.mute` | Mutes a player, preventing them from sending messages or whispers.
`/unmute` | None | `carbon.mute.unmute` | Unmutes a player, allowing them to use chat and send whispers.
`/muteinfo <player>` | `/muted` | `carbon.mute.info` | Shows if a player is muted or not.
`/nickname <player>` | `/nick` | `carbon.nickname` | Shows a player's nickname.
`/nickname --player` | `/nick --p` | `carbon.nickname.others` | Checks/sets other players' nicknames.
`/nickname --nickname` | `/nick --n` | `carbon.nickname.set` | Sets your/other players' nicknames.
`/nickname --reset` | `/nick --r` | `carbon.nickname.set` | Resets your/other players' nicknames.
`/updateusername` | `/updatename` | `carbon.updateusername` | Resets your/other players' nicknames.
`/carbon reload` | None | `carbon.reload` | Reloads Carbon's config, channel settings, and translations.
`/filter` | None | `carbon.filter` | Toggles optional chat filter defined in [config.conf](config.conf)
`/reply` | `/r` | `carbon.whisper.reply` | Sends a message to the last player who messaged you.
`/continue` | `/c` | `carbon.whisper.continue` | Sends a message to the last player whispered.
`/whisper` | `/w`, `message`, `msg`, `m`, `tell` | `carbon.whisper` | Sends a private message to another player.
`/togglemsg` | `/togglepm` | `carbon.togglemsg` | Hides/shows incoming private messages.
`/carbondebug` | `/cdebug` | `carbon.debug` | Allows the sender to quickly check what carbon thinks the player's primary and non-primary groups are.
`/carbon help` | None | `carbon.help` | Command description.