---
title: Murmur
description: An unofficial, community-developed Colibri client for the Nintendo Wii U. Pre-release and not yet run on a console.
date: 2026-12-10
tags: [wii-u, c, colibri, atproto, chat, homebrew]
draft: false
atUri: "at://did:plc:ofrbh253gwicbkc5nktqepol/site.standard.document/3n4czqo7kg62n"
---

[Murmur](https://github.com/ewanc26/murmur) is an unofficial, community-developed Colibri client for the Nintendo Wii U. It is built from [Cobalt](https://github.com/ewanc26/cobalt) and uses the [Wolfram](https://github.com/ewanc26/wolfram) AT Protocol SDK.

Murmur is an independent community project. It is not endorsed by, affiliated with, or connected to Nintendo or Colibri, and it uses no Nintendo or Colibri branding.

**Version 0.2.1. Pre-release. Not yet run on a console.** Everything builds with devkitPPC and passes the host tests, but it has not been run on a Wii U or talked to Colibri from one. Treat the network flows as written, not as working.

## What it does

- Signs in with an app password, or through a hosted Wolfram OAuth node (see [authentication](#authentication) for the catch)
- Shows the Spaces you belong to, then each Space's channels
- Shows a channel's recent messages, newest at the bottom, with each author's name, handle and how long ago they wrote
- Shows pictures in messages with a full-size viewer, and a chip for each video, audio or other file
- Sends messages, typed on Murmur's own on-screen keyboard
- Works with TV + GamePad and Off-TV Play, using the D-pad, either stick and touch
- Keeps Spaces, channels and recent messages on the SD card, so a screen shows its last state while it fetches
- Includes a diagnostics screen covering paths, networking, TLS, Wolfram and session state

Voice channels are listed but do not open. Direct messages, moderation, notifications, search, reactions, uploads and themes are not in 0.1.

## Requirements

- A Wii U with the Homebrew Launcher, or a homebrew setup that can run `.wuhb` files
- An SD card
- A Colibri account with an app password, or a Wolfram OAuth node that accepts it

## Installing

Copy `murmur.wuhb` to `sd:/wiiu/apps/murmur.wuhb` and start it from the Homebrew Launcher.

### Entropy seed

Murmur needs a per-installation entropy seed. Build with `make bundle` to create `dist/wiiu/apps/murmur/entropy.bin`, then copy the bundle to the SD card. The first run asks you to scribble on the GamePad to add randomness to the seed.

## Authentication

Murmur can sign in with an app password, or through a Wolfram OAuth node. The OAuth route may not work for Colibri yet, so an app password is the reliable choice for now.

Signing in by scanning a QR code straight to your own authorisation server is partly built but **not switched on**. It needs OAuth support in Wolfram and a relay that is not deployed, and it has not had a console pass.

## Building

You need devkitPro with devkitPPC and the WUT SDK, the Wii U SDL2 and SDL2_ttf portlibs, Wii U curl and mbedTLS, and a sibling checkout of Wolfram at the version in `wolfram.ref`. OpenSSL is needed to generate the entropy seed.

```sh
git clone https://github.com/ewanc26/wolfram ../wolfram

cd ../wolfram
cmake -S . -B build-wiiu \
  -DCMAKE_TOOLCHAIN_FILE=$PWD/.devdeps/wiiu.cmake \
  -DWOLFRAM_BUILD_WIIU=ON \
  -DWOLFRAM_BUILD_TESTS=OFF \
  -DWOLFRAM_BUILD_EXAMPLES=OFF
cmake --build build-wiiu -j8 --target wolfram

cd ../murmur
make
```

Murmur looks for Wolfram at `../wolfram/build-wiiu`. Set `WOLFRAM_ROOT` and `WOLFRAM_BUILD` (as an absolute path) to point it elsewhere. A build without Wolfram boots but cannot sign in, and `make bundle` refuses to make one.

| Command | Purpose |
|---|---|
| `make` | Build the Wii U application |
| `make bundle` | Build the application and create a per-installation entropy seed |
| `make test` | Run the host-side test suite |
| `make cacert` | Refresh the bundled TLS trust store |
| `make clean` | Remove generated build and test output |

The Wii U curl port has no certificate store, so `make cacert` fetches Mozilla's CA bundle into `romfs/cacert.pem`. It is not committed, because a stale copy would fail on the console months later looking like a network fault.

## Testing

```sh
make test
```

This runs a compile sweep with and without Wolfram, a link check against a host build of Wolfram, and unit tests covering Colibri's response parsing, message bodies and write routing, the SD card cache, the credential store, the keyboard, list navigation, entropy gathering and the request handshake.

`make -C tests mockup` draws every screen from invented data on a PC. These pictures show what the drawing code does, not what a console does.

## Licence

Murmur is licensed under the GNU Affero General Public License v3.0. Bundled fonts have their own licences.
