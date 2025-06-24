### **Note! If you are using the latest version 1.4.1+ check the [new permissions](https://github.com/SyntaxDevTeam/PunisherX/wiki/PunisherX-2.0#new-permissions-system).**

The plugin offers a comprehensive set of permissions to manage access to its various features. Below is a categorized list of available permissions along with their descriptions.

## Command Permissions

| Permission               | Description                                                                                      |
|--------------------------|--------------------------------------------------------------------------------------------------|
| `punisherx.warn`         | Allows issuing warnings to players.                                                              |
| `punisherx.unwarn`       | Enables revoking the last warning given to a player.                                            |
| `punisherx.mute`         | Allows muting a player, preventing them from writing in public chat.                             |
| `punisherx.unmute`       | Enables unmuting a player.                                                                       |
| `punisherx.ban`          | Allows banning a player, preventing them from joining the server.                                |
| `punisherx.banip`        | Enables banning a player's IP address, blocking access from that address.                        |
| `punisherx.unban`        | Allows unbanning a player or IP address.                                                         |
| `punisherx.clearall`     | Enables clearing all active penalties for a given player.                                        |
| `punisherx.jail`         | Allows jailing a player in a specified location for a set duration.                              |
| `punisherx.unjail`       | Enables releasing a player from jail, teleporting them to "World Spawn."                         |
| `punisherx.setjail`      | Allows setting the jail area with a specified radius.                                            |
| `punisherx.kick`         | Enables kicking a player from the server with a specified reason.                                |
| `punisherx.check`        | Allows checking the active penalties of a given player. Not required if the player checks themselves. |
| `punisherx.view_ip`      | Allows viewing the player's IP in the `/check` command.                                          |
| `punisherx.history`      | Enables checking the entire penalty history of a given player. Not required if the player checks themselves. |
| `punisherx.banlist`      | Displays a list of all banned players.                                                           |
| `punisherx.help`         | Displays the help screen with available commands.                                                |
| `punisherx.version`      | Shows the current version of the plugin with information about it.                               |
| `punisherx.reload`       | Allows reloading the config file.                                                                |
| `punisherx.export`       | Enables making a database backup.                                                                |
| `punisherx.import`       | Allows importing a database backup.                                                              |

## Visibility of Chat Messages

| Permission                  | Description                                                                                      |
|-----------------------------|--------------------------------------------------------------------------------------------------|
| `punisherx.see.ban`         | Allows viewing ban notifications in chat.                                                        |
| `punisherx.see.banip`       | Allows viewing IP ban notifications in chat.                                                     |
| `punisherx.see.unban`       | Allows viewing unban notifications in chat.                                                      |
| `punisherx.see.jail`        | Allows viewing jail notifications in chat.                                                       |
| `punisherx.see.unjail`      | Allows viewing unjail notifications in chat.                                                     |
| `punisherx.see.mute`        | Allows viewing mute notifications in chat.                                                       |
| `punisherx.see.warns`       | Allows viewing warning notifications in chat.                                                    |
| `punisherx.see.kick`        | Allows viewing kick notifications in chat.                                                       |
| `punisherx.update.notify`   | Notifies about plugin updates.                                                                   |

## Bypass Permissions

These permissions prevent the execution of specific commands on authorized users.

| Permission                    | Description                                                                                      |
|-------------------------------|--------------------------------------------------------------------------------------------------|
| `punisherx.bypass.warn`       | Prevents warnings from being issued to the user.                                                 |
| `punisherx.bypass.mute`       | Prevents the user from being muted.                                                              |
| `punisherx.bypass.jail`       | Prevents the user from being jailed.                                                             |
| `punisherx.bypass.ban`        | Prevents the user from being banned.                                                             |
| `punisherx.bypass.banip`      | Prevents the user's IP from being banned. Does not work when using the IP number directly.       |
