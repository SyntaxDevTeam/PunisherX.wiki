## Overview
The PunisherX API allows developers to interact with the punishment system of the PunisherX plugin. It provides methods to query active punishments, view a player’s punishment history, and retrieve details about banned players.

## Adding PunisherX to Your Project
Add PunisherX API to your project using the methods below...

For Gradle (kotlin):
```kotlin
repositories {
    maven {
        name = "syntaxdevteam-releases"
        url  = uri("https://nexus.syntaxdevteam.pl/repository/maven-releases/")
    }
}
```

```kotlin
dependencies {
    compileOnly("pl.syntaxdevteam.punisher:PunisherX:1.4.1")
}
```

If you are using maven, you can add API to your plugin by adding it to pom.xml like so...
```xml
<repository>
  <id>syntaxdevteam-releases</id>
  <url>https://nexus.syntaxdevteam.pl/repository/maven-releases/</url>
</repository>
```


```xml
<dependency>
  <groupId>pl.syntaxdevteam.punisher</groupId>
  <artifactId>PunisherX</artifactId>
  <version>1.4.1</version>
</dependency>
```

## API Methods

**1. Retrieve the list of 10 last given punishments**

Method: getLastTenPunishmentHistory(uuid: String): CompletableFuture<List<PunishmentData>>

This method retrieves the last ten punishment records for a player.


**Example Usage:**

Kotlin:
```kotlin
    override fun onEnable() {
        val api = server.servicesManager
            .load(PunisherXApi::class.java)
            ?: run {
                logger.severe("PunisherX API is not available – disabling plugin.")
                server.pluginManager.disablePlugin(this)
                return;
            }
    }
```
```kotlin
api.getLastTenPunishmentHistory(player.uniqueId.toString())
    .thenAccept { list ->
        list.forEach {
            println("Punishment: ${it.type}, Reason: ${it.reason}, Operator: ${it.operator}")
        }
    }
```

Java:
```java
@Override
public void onEnable() {
    PunisherXApi api = getServer().getServicesManager()
        .load(PunisherXApi.class);
    if (api == null) {
        getLogger().severe("PunisherX API is not available – disabling plugin.");
        getServer().getPluginManager().disablePlugin(this);
        return;
    }

    // API Usage Example
    api.getLastTenPunishmentHistory(player.getUniqueId().toString())
        .thenAccept(list -> {
            for (PunishmentData data : list) {
                System.out.println("Punishment: " + data.getType() +
                    ", Reason: " + data.getReason() +
                    ", Operator: " + data.getOperator());
            }
        });
}
```
---
**2. Retrieve the list of 10 last active punishments**

Method: getLastTenActivePunishments(uuid: String): CompletableFuture<List<PunishmentData>>

**Example Usage:**

Kotlin:
```kotlin
api.getLastTenActivePunishments(player.uniqueId.toString())
    .thenAccept { list ->
        list.forEach {
        println("Active Punishment: ${it.type}, Reason: ${it.reason}, Ends: ${it.end}")
    }
}
```
Java:
```java
    // API Usage Example
    api.getLastTenActivePunishments(player.getUniqueId().toString())
    .thenAccept(list -> {
        for (PunishmentData data : list) {
            System.out.println("Active Punishment: " + data.getType() +
                ", Reason: " + data.getReason() +
                ", Ends: " + data.getEnd());
        }
    });
```
---

**3. Filter Active Punishments**

Method: getActivePunishments(uuid: String, type: String? = "ALL"): CompletableFuture<List<PunishmentData>>

This method retrieves all active punishments for a player, with an optional filter by punishment type.

## Punishment Types
PunisherX supports the following punishment types:
- `KICK` - Player is kicked from the server.
- `WARN` - Player receives a warning.
- `MUTE` - Player is muted and cannot send chat messages.
- `JAIL` - Player is jailed in a designated area.
- `BAN` - Player is banned from the server.
- `BANIP` - Player's IP is banned from the server.

## Response Example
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

## Additional Methods
Other available API methods include:
- `getPunishmentHistory(uuid: String, type: String? = "ALL")`
- `getBannedPlayers(limit: Int, offset: Int)`
- `getHistoryBannedPlayers(limit: Int, offset: Int)`


