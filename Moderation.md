|Name|Aliases   |Args   |Example   |Usage
|---|---|---|---|---|
|**!ban** | forceban hackban | member or ID [reason] | !ban 102130103012 raiding | Bans the member from the server. This works even if the member isn't on the server. If you supply a reason, it will show up in the modlogs and in discord's built in audit log |
|**!muterole** | -- | Role | !muterole kids table | Selects a role to use for the mute command |
|**!muterole create** | -- | [name] | !muterole create shhh | Creates a new role, adds the role as a channel override with "send messages" turned off for all text channels and sets it as the server's muterole.
|**!mute** | -- | user [time [reason]] | !mute @Carl#0001 20h45m spamming | Mutes a member (using the muterole, read above) for the specified time. If no time is given, it will mute indefinitely. If a reason is given, it shows up in the mod logs.|
|**!unmute** | -- | user | !unmute @Carl#0001 | Unmutes a member |
|**!kick** | -- | user [reason] | !kick @Carl#0001 racism | Kicks a member. Reason shows up in the modlogs and in audit logs |
|**!softban**| -- | user [reason] | !softban @Carl#0001 go away | Bans and immediately unbans a member to clear 48 hours of message history. |
|**!tempban** | -- | user time [reason] | !tempban @Carl#0001 20h big ugly | Bans a user for the specified duration regardless if they're on the server or not. |
|**!massban** | -- | users | !massban 123124151241 @Carl#0001 12152252634 123123901231 | Bans more than one person, each ban shows up in the modlog. |
|**!warn** | -- | user [reason] | !warn @Carl#0001 do not spam reactions | Warns a user, pms them the reason and posts it to the modlog. |
|**!removewarn** | -- | case_id | !removewarn 17 | Removes a warning by its case id. |
|**!clearwarn** | -- | user | !clearwarn @Carl#0001 | Removes all warnings from a user. |
|**!purge**   |-- | howmany   | !purge 200  | Purges the last howmany messages.   |
|**!purge bot** | -- | prefix howmany | !purge bot ? 20 | Purges the bot messages (and messages with the specified prefix) from the last howmany messages.|
|**!purge contains** | -- | substring | !purge contains thanos | Purges messages containing the substring |
|**!purge user** | -- | user howmany | !purge user @Carl#0001 20 | Purges messages from the user |
|**!purge all** | -- | howmany=100 | !purge all 13 | Purges the last howmany messages |
|**!purge embeds** | -- | howmany=100 | !purge embeds 12 | Purges the last howmany messages with embeds |
|**!purge emoji** | -- | howmany=100 | !purge emoji | Purges the last howmany messages containing custom emoji |
|**!purge files** | -- | howmany=100 | !purge files | Purges messages with attachments |
|**!purge images** | -- | howmany=100 | !purge images | Purges messages with attachments or embeds |
|**!purge links** | -- | howmany=100 | !purge links | Purges messages with links |
|**!purge reactions** | -- | howmany=100 | !purge reactions | Purges reactions from messages |
|**!cleanup** | -- | howmany=100 | -- | Sort of like !purge bot except just for carlbot and works for all prefixes |