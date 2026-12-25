---
title: clyde
description: "A general-purpose bot for Colibri Social spaces, written in Rust: roles, moderation, automod, logging, greetings and custom commands."
date: 2026-12-25
tags: [rust, colibri, atproto, bot]
draft: false
---

[clyde](https://github.com/ewanc26/clyde) is a general-purpose bot for Colibri Social spaces, written in Rust. It aims to cover the same ground as Carl-bot does for Discord; the [feature map](https://github.com/ewanc26/clyde/blob/main/docs/carl-parity.md) records what is done and what is open. The project website is [clyde.croft.click](https://clyde.croft.click).

## Features

- Join, sticky, reaction and timed roles, and granting a role to everyone on a public list
- Welcome and farewell messages, repeaters, and RSS, Atom and Bluesky account feeds
- Moderation with case records, automod for word lists and message rate, and split logging channels
- Levels and XP, reminders, polls, birthdays, suggestions and a starboard
- Custom commands and keyword triggers with variables and conditionals

## Running it

You need Rust, a bot account that a space admin has invited, and a bot role that includes `role.manage`. `cargo run --release -- doctor` checks the setup without changing anything. There is no packaged release yet, so build from source; see the [README](https://github.com/ewanc26/clyde#setup).

## Licence

AGPL-3.0 — see [LICENSE](https://github.com/ewanc26/clyde/blob/main/LICENSE).
