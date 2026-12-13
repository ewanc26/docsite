---
title: atmospheric-pumpkin
description: "AT Protocol integration for the Pumpkin Minecraft: Java Edition server. Post text and screenshots to Bluesky, Spark or Grain, reply and react, and read notifications and public graph data without leaving the game."
date: 2026-12-10
tags: [minecraft, pumpkin, rust, wasm, atproto, bluesky, plugin]
draft: false
atUri: "at://did:plc:ofrbh253gwicbkc5nktqepol/site.standard.document/3n4czqogbwb2e"
---

[atmospheric-pumpkin](https://github.com/ewanc26/atmospheric-pumpkin) connects [Pumpkin](https://github.com/Pumpkin-MC/Pumpkin), the Rust Minecraft: Java Edition server, to the AT Protocol. Post text and screenshots to Bluesky, Spark or Grain, reply and react, and read notifications, profiles and public graph data without leaving the game.

> Independent project. It is not affiliated with Mojang, Microsoft, Bluesky PBC, or the Pumpkin project. It is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.

It succeeds [jollywhoppers-socialsync](https://github.com/ewanc26/jollywhoppers-socialsync), the Paper plugin that linked Minecraft players to AT Protocol identities. It is rebuilt for Pumpkin as a WASM plugin with a loopback bridge.

## Status

**v0.13.0** is the current release. The plugin runs on the server through a loopback bridge, and an optional Fabric client companion restores screenshots, keybinds, HUD status and session screens. Public reads work signed out. Posting and record writes need an account on the configured PDS.

Not yet: a live-world playtest of the Pumpkin build (the isolated staging gates have passed), full core-NBT restore, which stays server-side, and in-game skin application.

## Features

- **Post from the game.** Publish text with `/atmospheric post`, or the latest screenshot or your current position from a keybind. Death messages, advancement announcements and automatic screenshot posting are optional. Screenshots can go to Bluesky, Spark or Grain.
- **Join the conversation.** Reply to, like or repost any Bluesky post, from its AT-URI or its bsky.app URL.
- **Notifications in the HUD.** A digest line, a poll timer and a cursor that survives restarts.
- **Edit your profile.** `/atmospheric profile-set` updates the logged-in account's display name, description, pronouns, avatar or banner.
- **Read the public side.** Lists, labels, player presence, skins, chat history, public collections, server profiles, and follows, followers, blocks and mutes.
- **Sign in properly.** OAuth in the system browser, with app passwords as the fallback.
- **Run a server account.** `/atmospheric server-account login <handle>` gives the server its own OAuth identity, separate from the player.
- **Link players across the server.** The optional `atmospheric-server` process maps Minecraft UUIDs to DIDs. A player runs `/atmospheric link` in game, opens the one-time URL and signs in with Bluesky.
- **Verified handles and warrants.** `/atmospheric verify` proves a handle belongs to the logged-in account by checking a signed commit against the account's PLC document. `/atmospheric warrants` reads cosmetic ranks, which count only when signed by a key you pin in `warrant_issuers`.
- **Keep I/O off the game thread.** All network and disk I/O runs on one worker thread.

Some server-side features are experimental and off by default: the Continuity Watchman, the Ledger of Decisions and operator grants.

## Requirements

| | |
| --- | --- |
| Rust | 1.95 or newer (pinned by `rust-toolchain.toml`) |
| Game | Minecraft: Java Edition 26.3 through the official launcher |
| Account | An AT Protocol account on the configured PDS, such as Bluesky |
| OS | Linux for native staging; the worker is released for Linux x86_64, macOS arm64 and Windows x86_64 |
| Docker | Optional, for the server-side identity service and its end-to-end test |

## Install

There are three parts.

1. **Server plugin.** Build `atmospheric_pumpkin.wasm` with `./scripts/build-pumpkin.sh`, or download it from the releases page, and copy it to the server's `plugins/` folder. Pre-approve only `network.tcp.connect`, `network.loopback`, `fs.read.data` and `fs.write.data`.
2. **Bridge.** Run `atmospheric-bridge` on the server host, bound to `127.0.0.1`, with `ATMOSPHERIC_BRIDGE_TOKEN` set. The plugin's `config.json` holds the same token. The bridge is the only process that talks to the AT Protocol.
3. **Client companion (optional).** Copy the Fabric companion jar to each player's `mods/` folder. It needs Minecraft 26.3, Fabric Loader 0.20.1 or newer, Fabric API and Java 25 or newer. It holds no credentials.

The worker's files live in the bridge's `--data-dir`. Nothing is written to a world save. Set `join_gate` only after the worker has real credentials.

## Build

```bash
git clone https://github.com/ewanc26/atmospheric-pumpkin.git
cd atmospheric-pumpkin
cargo fetch --locked
cargo test --workspace --locked
./scripts/build-pumpkin.sh                    # prints the plugin .wasm path
cargo build --release -p atmospheric-bridge   # loopback bridge
cargo build --release -p atmospheric-server   # optional identity service
```

The Fabric companion builds with Gradle from `fabric/` (`./gradlew clean build`, Java 25 or newer). The repository's `CONTRIBUTING.md` lists the format, lint and test gates, and `docs/PUMPKIN_PORT.md` has the full plugin and companion steps.

## Network use

Writes go to your own PDS, and public reads go to the configured AppView or the subject's PDS. The other requests are the identity link claim, the join-time link lookup against the server URL you configure, and the public profile read for linked players. Nothing else leaves the server.

## Licence

atmospheric-pumpkin is licensed under the GNU Affero General Public License v3.0.
