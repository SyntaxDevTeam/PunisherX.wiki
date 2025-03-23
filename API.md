## Overview
PunisherX API provides a way to manage and retrieve punishment data for players asynchronously. This API is designed to be lightweight, efficient, and non-blocking, ensuring smooth integration into your plugins without affecting server performance.

## Getting Started
To use the PunisherX API in your plugin, ensure you have PunisherX installed on your server. Then, load the API using the Bukkit Services Manager:

```kotlin
private lateinit var api: PunisherXApi

override fun onEnable() {
    api = server.servicesManager.load(PunisherXApi::class.java)
        ?: run {
            logger.severe("PunisherX API not found! Make sure the plugin is installed.")
            return
        }
    logger.info("Successfully loaded PunisherX API!")
}
```

## API Methods
All methods return `CompletableFuture`, allowing for asynchronous execution without blocking the main server thread.

### 1. Retrieve Last 10 Punishment History Entries
```kotlin
api.getLastTenPunishmentHistory(uuid).thenAccept { punishments ->
    punishments.forEach { punishment ->
        println("Punishment: ${punishment.type}, Reason: ${punishment.reason}, Expiry: ${punishment.end}, Issued By: ${punishment.operator}")
    }
}
```
#### Response Example:
```json
[
  {
    "uuid": "player-uuid",
    "type": "BAN",
    "reason": "Cheating",
    "operator": "Admin",
    "end": "2025-06-01T12:00:00Z"
  },
  ...
]
```

### 2. Retrieve Last 10 Active Punishments
```kotlin
api.getLastTenActivePunishments(uuid).thenAccept { punishments ->
    punishments.forEach { punishment ->
        println("Active Punishment: ${punishment.type}, Reason: ${punishment.reason}, Expiry: ${punishment.end}")
    }
}
```
#### Response Example:
```json
[
  {
    "uuid": "player-uuid",
    "type": "MUTE",
    "reason": "Toxic behavior",
    "operator": "Moderator",
    "end": "2025-05-15T18:30:00Z"
  }
]
```

### 3. Retrieve All Active Punishments for a Player
```kotlin
api.getActivePunishments(uuid).thenAccept { punishments ->
    punishments.forEach { punishment ->
        println("Active Punishment: ${punishment.type}, Issued To: ${punishment.uuid}")
    }
}
```

### 4. Retrieve Full Punishment History for a Player
```kotlin
api.getPunishmentHistory(uuid).thenAccept { punishments ->
    punishments.forEach { punishment ->
        println("Punishment History: ${punishment.type}, Issued To: ${punishment.uuid}")
    }
}
```

### 5. Retrieve Active Punishments for a Specific Type
```kotlin
api.getActivePunishments(uuid, "MUTE").thenAccept { punishments ->
    punishments.forEach { punishment ->
        println("Active Mute: ${punishment.type}, Issued To: ${punishment.uuid}")
    }
}
```

### 6. Retrieve Punishment History for a Specific Type
```kotlin
api.getPunishmentHistory(uuid, "BAN").thenAccept { punishments ->
    punishments.forEach { punishment ->
        println("Ban History: ${punishment.type}, Issued To: ${punishment.uuid}")
    }
}
```

## Example Plugin Integration
Here's an example command that fetches punishment data for a player:

```kotlin
package pl.syntaxdevteam.punisher.test

import org.bukkit.command.CommandSender
import org.bukkit.plugin.java.JavaPlugin
import pl.syntaxdevteam.punisher.api.PunisherXApi

class PunisherXTest : JavaPlugin() {
    private lateinit var api: PunisherXApi

    override fun onEnable() {
        api = server.servicesManager.load(PunisherXApi::class.java)
            ?: run {
                logger.severe("PunisherX API not found!")
                return
            }
        logger.info("PunisherX API loaded!")
    }

    fun testAllMethods(sender: CommandSender, uuid: String) {
        sender.sendMessage("§eTesting PunisherX API for UUID: $uuid")

        api.getLastTenPunishmentHistory(uuid).thenAccept { punishments ->
            sender.sendMessage("§aLast 10 Punishments:")
            punishments.forEach { sender.sendMessage("§7- ${it.type} for ${it.reason}, until ${it.end}") }
        }
    }
}
```

## Notes
- Ensure that PunisherX is installed and running on the server.
- API methods return `CompletableFuture`, so always use `.thenAccept {}` to handle responses asynchronously.
- Punishment types include: `WARN`, `MUTE`, `JAIL`, `BAN`.

This documentation provides everything needed to integrate and utilize the PunisherX API effectively. 🚀

