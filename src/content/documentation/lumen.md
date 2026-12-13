---
title: Lumen
description: An unofficial, community-developed Stream.place viewer for the Nintendo Wii U. A viewing client only, in early development and not yet run on a console.
date: 2026-12-10
tags: [wii-u, c, stream-place, atproto, video, homebrew]
draft: false
atUri: "at://did:plc:ofrbh253gwicbkc5nktqepol/site.standard.document/3n4czqobfyg2n"
---

[Lumen](https://github.com/ewanc26/lumen) is an unofficial, community-developed [Stream.place](https://stream.place) viewer for the Nintendo Wii U. It lets you discover and watch Stream.place content on the console. It is a **viewing client only**: it does not broadcast, upload or create streams.

Lumen is an independent community project. It is not endorsed by, affiliated with, or connected to Nintendo or Stream.place, and it uses no Nintendo or Stream.place branding.

## Status

**Early development, and not yet run on a Wii U or an emulator.** The app foundation, the browsing screens, a bounded H.264/AAC playback engine, host tests and the Wii U cross-build exist. Nothing has been verified on hardware yet. The testing record is in [`docs/TESTING.md`](https://github.com/ewanc26/lumen/blob/main/docs/TESTING.md), and live API responses are logged in [`docs/RESEARCH.md`](https://github.com/ewanc26/lumen/blob/main/docs/RESEARCH.md).

### What it does

- **Screens:** Discover, Live, Videos, Creators and Settings. The Live list is bounded at 50 streams, matching the documented default.
- **Creator search:** a handle-prefix typeahead. Stream.place has no documented full-text search for videos or streams, so Lumen does not offer one.
- **Playback:** the H.264 (Main or High profile) with AAC-LC audio subset in fMP4 HLS. Anything else (Opus, HEVC, VP9, AV1, SAMPLE-AES, DRM, MPEG-TS) is reported as unsupported.
- **Input:** the D-pad, keyboard, both sticks and touch. Every action is reachable without touch.

### Known limitations

- Videos stop at 40 items in memory. "Load more" fetches the next page, then stops at the cap.
- Thumbnail loading is not verified on an emulator or console.
- Playback recovery (retries and renewal of expired signed URLs) is host-tested only.
- There is no release yet, so there is no `.wuhb` to download.

## Architecture

- **Language:** C, built on devkitPro/WUT, with SDL2 for dual-screen rendering.
- **HTTPS and XRPC:** [Wolfram](https://github.com/ewanc26/wolfram), the only HTTPS layer, pinned in `wolfram.ref`.
- **Playback:** [FFmpeg-wiiu](https://github.com/GaryOderNichts/FFmpeg-wiiu), with only `libavformat`, `libavcodec` and `libavutil` built and networking disabled.
- **Reference:** [Cobalt](https://github.com/ewanc26/cobalt) for Wii U application conventions. It is not a runtime dependency.

The Stream.place API, playback, UI, input and storage are separate modules. Lumen uses only the documented `place.stream.*` viewer endpoints.

## Build and test

```sh
make setup-host                # host-only: checkout and verify pinned sources
make test                      # host tests, log-redaction and CA-expiry checks

export DEVKITPRO=/opt/devkitpro
export DEVKITPPC=/opt/devkitpro/devkitPPC
make setup                     # build the pinned Wolfram and playback libraries
make                           # Wii U cross-build: lumen.rpx and lumen.wuhb
make bundle                    # copy the WUHB and create an entropy seed if absent
```

A successful cross-build shows that Lumen, Wolfram and the minimal FFmpeg-wiiu libraries compile and package together. It does not show that anything runs on an emulator or console.

## Install

Copy `lumen.wuhb` to `sd:/wiiu/apps/lumen.wuhb`, or use the `dist/` layout from `make bundle`, and launch it from the Wii U HOME Menu with Aroma. On first launch, `sd:/wiiu/apps/lumen/entropy.bin` must exist. `make bundle` creates it only when it is absent.

## Logs

Lumen writes `sd:/wiiu/apps/lumen/lumen.log` when the SD card is available. Debug lines are on by default and cover requests, playlist and chunk sizes, and thumbnail fetches. URLs have their query strings replaced with `[query]`, and tokens, `sid` values and signed URLs are never written. When the log passes 256 KiB it rotates to `lumen.log.old`.

## Licence

AGPL-3.0-only.
