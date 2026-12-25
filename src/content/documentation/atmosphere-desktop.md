---
title: atmosphere-desktop
description: "Bluesky and the AT Protocol built into the Linux desktop: account name and picture, notifications, posting, at:// links and search."
date: 2026-12-25
tags: [c, linux, gtk, atproto, bluesky, desktop]
draft: false
---

[atmosphere-desktop](https://github.com/ewanc26/atmosphere-desktop) builds Bluesky and the AT Protocol into the Linux desktop, using freedesktop standards where they exist so that it works across GNOME, KDE Plasma and other mainstream desktops. It is written in C on [Wolfram](/projects/wolfram).

## What it does

- Uses your profile name and picture for your Linux account
- Shows replies, mentions, quotes, likes, reposts and follows as desktop notifications
- Posts text and images, including from the Nautilus, Dolphin and Nemo file managers
- Opens `at://` links in your web client
- Finds accounts, hashtags and starter packs from GNOME's Activities search or KRunner

Reading public data needs no sign-in. Posting and notifications use a Bluesky app password kept in the desktop keyring.

## Installing

There is no release yet, so build from source: install libwolfram first, then follow the [README](https://github.com/ewanc26/atmosphere-desktop#install).

## Licence

AGPL-3.0 — see [LICENSE](https://github.com/ewanc26/atmosphere-desktop/blob/main/LICENSE).
