---
title: atstore-terminal
description: A CLI and full-screen terminal browser for at-store, the open directory of Atmosphere apps.
date: 2026-12-10
tags: [atproto, cli, typescript, nodejs, tui, directory]
draft: false
atUri: "at://did:plc:ofrbh253gwicbkc5nktqepol/site.standard.document/3n4czqoep2i25"
---

[atstore-terminal](https://github.com/ewanc26/atstore-terminal) is a command-line tool and full-screen terminal browser for [at-store](https://atstore.fyi/en/about), the open directory of Atmosphere apps.

Listings are public `fyi.atstore.listing.detail` records on their makers' PDSes. The tool talks to the public [XRPC API](https://atstore.fyi/developers/atproto), so you can browse without an account. It can also publish a review to your own PDS.

Built with [bomb.sh](https://bomb.sh): `@bomb.sh/router` for command routing, `@bomb.sh/args` for the TUI command bar, `@bomb.sh/tty` for the full-screen renderer, and `@clack/prompts` for the guided prompts.

## Install

```sh
npm install
npm run build
npm link        # makes `atstore` available on your PATH
```

Requires Node.js 22 or newer. Set `ATSTORE_URL` to point at a different at-store deployment. It defaults to `https://atstore.fyi`.

## Usage

```sh
atstore                         # guided prompts (Clack)
atstore tui                     # full-screen browser
atstore tui "bluesky client"    # open with a query

atstore search "bluesky client" --sort rating --tag social
atstore list --data app.bsky --has open-source --limit 50
atstore show @mu.social --reviews
atstore reviews "Witchsky" --all
atstore tags --pages 4
atstore describe

atstore login you.bsky.social   # OAuth via your own PDS
atstore whoami                  # inspect the stored session
atstore logout                  # revoke and remove it

atstore --json search "mu" --limit 5   # machine-readable output
```

`atstore login` opens your PDS's authorisation page in the browser, then redirects to a loopback port. You need to log in only to write, such as publishing a review.

## Licence

atstore-terminal is licensed under the GNU Affero General Public License v3.0.
