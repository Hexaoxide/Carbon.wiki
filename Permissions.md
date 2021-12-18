# Permissions
Carbon: `v2.0.5`  
The following is a list of permission nodes that are checked in the plugin, and their function:

Node | Function
| --- | --- |
carbon.channelname | Allows access to the /channel and /\<channelname> commands, as well as the ability to send messages in the channel.
carbon.channelname.see | Required to allow the player to see messages in the channel.
carbon.channelname.speak | Required to allow the player to send messages in the channel.
carbon.clearchat.clear | Clears the chat for all players except those with `carbon.chearchat.exempt`.
carbon.clearchat.exempt | Exempts the player from having their chat cleared when /clearchat is executed.
carbon.debug | Allows the sender to quickly check what carbon think's the player's primary and non-primary groups are.
carbon.help | Shows Carbon's help menu, detailing each part of Carbon's commands.
carbon.hideidentity | Prevents messages from the player from being blocked clientside.
carbon.ignore | Ignores the player, hiding messages they send in chat and in whispers.
carbon.ignore.exempt | Prevents the player from being ignored.
carbon.ignore.unignore | Removes the player from the sender's ignore list.
carbon.itemlink | Shows the player's held or equipped item in chat.
carbon.mute | Mutes the player, preventing them from sending messages or whispers.
carbon.mute.exempt | Prevents the player from being muted.
carbon.mute.info | Shows if the player is muted or now.
carbon.mute.notify | Notifies the player when someone else has been mute.
carbon.mute.unmute | Unmutes the player, allowing them to use chat and send whispers.
carbon.nickname | The nickname command, by default shows your nickname.
carbon.nickname.others | Checks/sets other player's nicknames.
carbon.nickname.see | Checks your/other player's nicknames.
carbon.nickname.self | Checks/sets your nickname.
carbon.nickname.set | Sets your/other player's nicknames.
carbon.reload | Reloads Carbon's config, channel settings, and translations.
carbon.whisper | Sends private messages to other players.
carbon.whisper.continue | Sends a message to the last player you whispered.
carbon.whisper.reply | Sends a message to the last player who messaged you.
carbon.whisper.vanished | Allows the player to send messages to vanished players.