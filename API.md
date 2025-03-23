## Overview
PunisherX API provides a way for developers to interact with the punishment system of the PunisherX plugin. It allows querying active punishments, punishment history, and specific details about banned players.

## Adding PunisherX to Your Project
Since PunisherX is not yet available in a public repository, you need to add the compiled JAR manually to your project.

1. Download the latest version of PunisherX (`PunisherX-1.4.0-DEV-all.jar`).
2. Place it in the `libs` directory of your project.
3. Add the following line to your `build.gradle.kts`:

```kotlin
dependencies {
    compileOnly(files("libs/PunisherX-1.4.0-DEV-all.jar"))
}
```

For Maven projects, use:
```xml
<dependencies>
    <dependency>
        <groupId>pl.syntaxdevteam</groupId>
        <artifactId>PunisherX</artifactId>
        <version>1.4.0-DEV</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

## API Methods

### Last 10 punishment history
`getLastTenPunishmentHistory(uuid: String): CompletableFuture<List<PunishmentData>>`
Retrieves the last ten punishment history records for a given player.

#### Example Usage
##### Kotlin
```kotlin
val api: PunisherXApi = server.servicesManager.load(PunisherXApi::class.java) ?: return
api.getLastTenPunishmentHistory(player.uniqueId.toString()).thenAccept { punishments ->
    punishments.forEach {
        println("Punishment: ${it.type}, Reason: ${it.reason}, Operator: ${it.operator}")
    }
}
```
##### Java
```java
PunisherXApi api = Bukkit.getServer().getServicesManager().load(PunisherXApi.class);
if (api == null) return;
api.getLastTenPunishmentHistory(player.getUniqueId().toString()).thenAccept(punishments -> {
    punishments.forEach(punishment -> {
        System.out.println("Punishment: " + punishment.getType() + ", Reason: " + punishment.getReason() + ", Operator: " + punishment.getOperator());
    });
});
```

### ### Last 10 active punishment
`getLastTenActivePunishments(uuid: String): CompletableFuture<List<PunishmentData>>`
Retrieves the last ten active punishments for a given player.

#### Example Usage
##### Kotlin
```kotlin
api.getLastTenActivePunishments(player.uniqueId.toString()).thenAccept { punishments ->
    punishments.forEach {
        println("Active Punishment: ${it.type}, Reason: ${it.reason}, Ends: ${it.end}")
    }
}
```
##### Java
```java
api.getLastTenActivePunishments(player.getUniqueId().toString()).thenAccept(punishments -> {
    punishments.forEach(punishment -> {
        System.out.println("Active Punishment: " + punishment.getType() + ", Reason: " + punishment.getReason() + ", Ends: " + punishment.getEnd());
    });
});
```

### Filtering active punishments
`getActivePunishments(uuid: String, type: String? = "ALL"): CompletableFuture<List<PunishmentData>>`
Retrieves all active punishments for a player, optionally filtered by type.

### Punishment Types
PunisherX supports the following punishment types:
- `KICK` - Player is kicked from the server.
- `WARN` - Player receives a warning.
- `MUTE` - Player is muted and cannot send chat messages.
- `JAIL` - Player is jailed in a designated area.
- `BAN` - Player is banned from the server.
- `BANIP` - Player's IP is banned from the server.

### Response Example
Each API call returns a list of `PunishmentData` objects:
```json
[
  {
    "id": 1,
    "uuid": "b4d3c2e1-1234-5678-90ab-cdef12345678",
    "type": "BAN",
    "reason": "Hacking",
    "start": "2025-03-20T15:30:00Z",
    "end": "2025-04-20T15:30:00Z",
    "name": "Notch",
    "operator": "Admin123"
  },
  {
    "id": 2,
    "uuid": "b4d3c2e1-1234-5678-90ab-cdef12345678",
    "type": "MUTE",
    "reason": "Spamming",
    "start": "2025-03-21T12:00:00Z",
    "end": "2025-03-28T12:00:00Z",
    "name": "Notch",
    "operator": "ModXYZ"
  }
]
```

### Additional Methods
Other API methods follow the same usage pattern:
- `getPunishmentHistory(uuid: String, type: String? = "ALL")`
- `getBannedPlayers(limit: Int, offset: Int)`
- `getHistoryBannedPlayers(limit: Int, offset: Int)`

## Conclusion
PunisherX API provides a simple and efficient way to retrieve punishment data for players. By following the examples above, developers can integrate this API seamlessly into their plugins.

