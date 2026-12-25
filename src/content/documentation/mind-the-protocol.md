---
title: Mind the Protocol
description: "An explainer for AT Protocol built as a Web Tile: a shelf of twelve short cartridges, each with a one-question quiz."
date: 2026-12-25
tags: [javascript, atproto, webtile, explainer]
draft: false
---

[Mind the Protocol](https://github.com/ewanc26/mind-the-protocol) is an explainer for AT Protocol, built as a [Web Tile](https://webtil.es/llms.txt). It is a cartridge shelf with twelve short cartridges: origin, identity, repo, Lexicons, XRPC, the firehose, AppViews, a post's journey, labels, sign-in, moving accounts and Spaces. Each has a one-question quiz.

The tile loads nothing from the network and keeps no data, so progress resets on reload. It is published at `at://did:plc:ofrbh253gwicbkc5nktqepol/ing.dasl.masl/3n4l5d4ha5s2m`.

## Run it locally

```sh
git clone https://github.com/ewanc26/mind-the-protocol
cd mind-the-protocol
python3 -m http.server 8000 --directory .
```

Then open `http://localhost:8000`.

## Licence

AGPL-3.0 — see [LICENSE](https://github.com/ewanc26/mind-the-protocol/blob/main/LICENSE).
