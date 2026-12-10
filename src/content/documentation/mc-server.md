---
title: mc-server
description: A personal Fabric Minecraft server in Docker Compose, with tunnelled public access through playit.gg and no port forwarding. Configured for small groups.
date: 2026-04-11
tags: [minecraft, docker, self-hosting, fabric]
draft: false
atUri: "at://did:plc:ofrbh253gwicbkc5nktqepol/site.standard.document/3mfyqfj56ww25"
---

[mc-server](https://github.com/ewanc26/mc-server) is a Dockerised Fabric Minecraft server configured for small groups. Public access goes through a [playit.gg](https://playit.gg) tunnel, so no port forwarding or DNS setup is needed.

## Prerequisites

- Docker Desktop, or OrbStack on macOS
- A [playit.gg](https://playit.gg) account

## Getting started

Clone the repository and copy the example environment file:

```bash
git clone https://github.com/ewanc26/mc-server.git
cd mc-server
cp .env.example .env
```

In `.env`, set at least:

- `MC_VERSION`, the Minecraft version. It is currently pinned to `26.1.2`, the version the Fabric mods target.
- `PLAYIT_SECRET`, which you leave blank for now.

Then run the auto-configuration script, which selects the Java image and JVM flags for that version. Plugins are managed separately through `MC_MODRINTH_PROJECTS` and `MC_SPIGET_RESOURCES` in `.env`.

```bash
MC_VERSION=26.1.2 ./scripts/auto_configure.sh
```

Start the server:

```bash
docker compose up -d
```

## Claim the playit.gg tunnel

On the first run, without a `PLAYIT_SECRET`, the playit agent prints a claim URL:

```bash
docker compose logs playit
```

Open the URL, sign in to playit.gg, and add a **Minecraft** tunnel pointing at `mc:25565`. Copy the secret key from the dashboard into `.env` as `PLAYIT_SECRET`, then recreate the playit container. A plain restart does not pick up the new secret.

```bash
docker compose up -d playit
```

The server is then reachable at the address shown in the playit dashboard.

For Bedrock access through a Geyser tunnel, see the [playit.gg tunnel setup](https://github.com/ewanc26/mc-server/blob/main/docs/playit.md#bedrock-geyser-tunnel) in the repository.

## Whitelisting players

Add player UUIDs, comma-separated, to `MC_WHITELIST` and `MC_OPS` in `.env`, then recreate the `mc` container. A plain restart does not pick up the new values.

```bash
docker compose up -d mc
```

You can also manage players in-game, or through RCON:

```bash
docker compose exec mc rcon-cli
```

## Scripts and day-to-day use

- `./scripts/setup_master.sh` is the main setup script. Run it first.
- `./scripts/server_status_mac.sh` and `./scripts/server_status_linux.sh` start, stop and check the server. `setup_master.sh` can set up an `mcserver` alias for them, so you can run `mcserver start`, `mcserver stop` or `mcserver status`.

World data and backups are stored outside the repository, in `MC_DATA_DIR` and `MC_BACKUP_DIR`, which default to a `data/` and `backups/` directory under `/Volumes/Storage/Server/MC/`. Automated backups run in an `mc-backup` sidecar container.

## Documentation

The repository's `docs/` directory has more detail on features, system requirements, usage, maintenance, troubleshooting and the server rules.

## Licence

See the repository's `LICENSE` file.
