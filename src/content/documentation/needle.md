---
title: Needle
description: "A native client for redthat, a community discussion site on AT Protocol, for iOS and Android. Early alpha and read-only."
date: 2026-12-25
tags: [kotlin, swift, ios, android, atproto]
draft: false
---

[Needle](https://github.com/ewanc26/needle) is a native client for [redthat](https://redth.at), a community discussion site on AT Protocol, for iOS and Android. It is an independent project, not affiliated with redthat.

## Status

**Early alpha. Not ready for general use.** The shared core can read a public circle anonymously, count votes and assemble comment threads, and both apps can open a public circle by handle and show its posts and comments. The apps cannot sign in, vote or post. The shared core can build and send posts, comments and votes, but only the sandbox tests can sign in to use it. There is no release.

## Structure

- `shared/` — Kotlin Multiplatform core
- `iOS/` — SwiftUI app
- `Android/` — Compose app, and the Gradle root
- `website/` — placeholder site and a draft of the OAuth client metadata

Build instructions are in the [README](https://github.com/ewanc26/needle#building).

## Licence

AGPL-3.0 — see [LICENSE](https://github.com/ewanc26/needle/blob/main/LICENSE).
