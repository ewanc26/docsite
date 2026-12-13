---
title: backup-on-leave
description: A server-side Fabric mod that creates a world backup when the last player leaves a Minecraft server.
date: 2026-12-10
tags: [minecraft, fabric, kotlin, server, backups]
draft: false
atUri: "at://did:plc:ofrbh253gwicbkc5nktqepol/site.standard.document/3n4czqod3ca25"
---

[backup-on-leave](https://github.com/ewanc26/backup-on-leave) is a server-side Fabric mod that creates a world backup when the last player leaves the server.

## Requirements

- Minecraft 26.1.2 Fabric server
- Java 25 or newer
- [Fabric API](https://modrinth.com/mod/fabric-api)
- [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin)
- [Simple Server Backups](https://modrinth.com/mod/simple-server-backups), which provides the `backup` command

## Installation

1. Download the latest JAR from the [releases page](https://github.com/ewanc26/backup-on-leave/releases), or build it (see below).
2. Put it in the server's `mods/` folder, next to the requirements above.
3. Start the server.

## Configuration

Settings are in `config/backup-on-leave.json`, created with defaults on first start. Restart the server after editing it.

```json
{
  "enabled": true,
  "onLeave": true,
  "onShutdown": false,
  "command": "backup create {name}",
  "leaveNamePrefix": "auto-leave-",
  "shutdownNamePrefix": "auto-shutdown-",
  "timestampFormat": "yyyyMMdd-HHmmss",
  "leaveDelayTicks": 0,
  "minIntervalMinutes": 0,
  "resourceChecks": true,
  "minFreeDiskPercent": 10,
  "maxLoadPerCore": 1.0,
  "maxAverageTickMillis": 45.0
}
```

| Setting | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Turns the mod off entirely when `false`. |
| `onLeave` | `true` | Back up when the last player leaves. |
| `onShutdown` | `false` | Back up when the server stops. |
| `command` | `backup create {name}` | Server command to run. `{name}` is replaced with the backup name, and it must be present. |
| `leaveNamePrefix` | `auto-leave-` | Prefix for backups made when the last player leaves. |
| `shutdownNamePrefix` | `auto-shutdown-` | Prefix for backups made when the server stops. |
| `timestampFormat` | `yyyyMMdd-HHmmss` | Java date format for the timestamp in the backup name. |
| `leaveDelayTicks` | `0` | How long to wait after the last player leaves before checking. |
| `minIntervalMinutes` | `0` | Minimum time between backups. |
| `resourceChecks` | `true` | Check disk, load and tick time before backing up. |
| `minFreeDiskPercent` | `10` | Skip the backup if free disk space is below this percentage. |
| `maxLoadPerCore` | `1.0` | Skip the backup if system load per core is above this. |
| `maxAverageTickMillis` | `45.0` | Skip the backup if the average server tick time is above this. |

## How it works

When the last player leaves, the mod waits `leaveDelayTicks`, then checks that the server is running, that nobody is online, and that `minIntervalMinutes` has passed since the last backup. If all of that holds and `resourceChecks` is on, it checks free disk space, system load and server tick time against the thresholds above. If any check fails, the backup is skipped and a warning is logged. Otherwise it runs `command` with the name `leaveNamePrefix` plus the timestamp.

A measurement that cannot be taken never blocks a backup.

If `onShutdown` is enabled, it also runs `command` with `shutdownNamePrefix` when the server stops.

The mod does not check whether the backup succeeded. Run `/backup list` to confirm.

## Building

```sh
./gradlew build
```

The mod JAR is written to `build/libs/`. The build runs the unit tests first.

## Licence

backup-on-leave is licensed under the GNU Affero General Public License v3.0.
