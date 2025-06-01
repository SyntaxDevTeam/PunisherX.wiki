**PunisherX 2.0** is a partially rewritten and improved version of the already excellent system for punishing players on the Minecraft server.

Without going into more details about the changes: We focused primarily on performance and reducing the load on the databases and ultimately the entire server. We improved many of our internal functions or the way they are used and most importantly we put a lot of emphasis on the use of cache


# New permissions system
## → Commands

| Permissions                  | Description                                                                                                     |
|------------------------------|----------------------------------------------------------------------------------------------------------|
| `punisherx.owner`            | Allows using the All PunisherX commands.                                                                 |
| `punisherx.cmd.ban`          | Allows banning a player, preventing them from joining the server.                                        |
| `punisherx.cmd.banip`        | Enables banning a player's IP address, blocking access from that address.                                |
| `punisherx.cmd.unban`        | Allows unbanning a player or IP address.                                                                 |
| `punisherx.cmd.jail`         | Allows jailing a player in a specified location for a set duration.                                      |
| `punisherx.cmd.unjail`       | Allows releasing a player from jail.                                                                     |
| `punisherx.cmd.kick`         | Enables kicking a player from the server with a specified reason.                                        |
| `punisherx.cmd.mute`         | Allows muting a player, preventing them from sending messages.                                            |
| `punisherx.cmd.unmute`       | Allows unmuting a player, restoring their ability to send messages.                                      |
| `punisherx.cmd.warn`         | Allows warning a player with a specified reason.                                                         |
| `punisherx.cmd.unwarn`       | Allows removing a warning from a player.                                                                  |
| `punisherx.cmd.change_reason`| Allows changing the reason for a punishment.                                                              |
| `punisherx.cmd.banlist`      | Displays a list of all banned players.                                                                    |
| `punisherx.cmd.check`        | Checks the punishments of a player.                                                                       |
| `punisherx.cmd.history`      | Enables checking the entire penalty history of a given player. Not required if the player checks themselves. |
| `punisherx.view_ip`        | Allows viewing the player's IP in the `/check` i `/history` command. |
| `punisherx.cmd.clear_all`    | Enables clearing all active penalties for a given player.                                                 |


## → Bypass permissions

| Permissions              | Description                                  |
|--------------------------|---------------------------------------|
| `punisherx.bypass`       | Allows bypassing all punishments.     |
| `punisherx.bypass.warn`  | Allows bypassing warnings.            |
| `punisherx.bypass.mute`  | Allows bypassing mutes.               |
| `punisherx.bypass.ban`   | Allows bypassing bans.                |
| `punisherx.bypass.banip` | Allows bypassing IP bans.             |
| `punisherx.bypass.jail`  | Allows bypassing jail sentences.      |
| `punisherx.bypass.kick`  | Allows bypassing kicks.               |

## → Permissions to view messages

| Permissions                | Description                                                           |
|----------------------------|----------------------------------------------------------------|
| `punisherx.see`            | Allows viewing all punishments.                                 |
| `punisherx.see.ban`        | Allows viewing ban punishments.                                 |
| `punisherx.see.banip`      | Allows viewing IP ban punishments.                              |
| `punisherx.see.unban`      | Allows viewing unban punishments.                               |
| `punisherx.see.jail`       | Allows viewing jail punishments.                                |
| `punisherx.see.unjail`     | Allows viewing unjail punishments.                              |
| `punisherx.see.mute`       | Allows viewing mute punishments.                                |
| `punisherx.see.unmute`     | Allows viewing unmute punishments.                              |
| `punisherx.see.warn`       | Allows viewing warn punishments.                                |
| `punisherx.see.unwarn`     | Allows viewing unwarn punishments.                              |
| `punisherx.see.kick`       | Allows viewing kick punishments.                                |
| `punisherx.see.update`     | Allows viewing update notifications.                            |



## → Secondary permissions

| Permissions              | Opis                                                  |
|--------------------------|-------------------------------------------------------|
| `punisherx.cmd.prx`      | Allows using the `/punisherx` i `/prx` command.       |

# New commands and settings

## → Commands

| Command              | Opis                                                  |
|--------------------------|-------------------------------------------------------|
| `/setjail`      | Improved the existing `/setjail` command for setting the jail location.       |
| `/setspawn`     | Added new commands for setting respawn location after serving a prison sentence |

