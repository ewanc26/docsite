---
title: Geode
description: Import a ZIP of images as a Colibri Social custom emoji pack, from the browser or the terminal.
date: 2026-12-10
tags: [geode, atproto, colibri, bluemoji, emoji, tools]
draft: false
---

Geode imports a ZIP of images as a [Colibri Social](https://colibri.social) custom emoji pack. Every PNG, WebP or GIF in the ZIP becomes one emoji, named after its file, and all of them go into one pack.

The emoji and the pack are written to your own account as [Bluemoji](https://colibri.social/docs/users/integrations/bluemoji) records. These are the same records Colibri writes when you upload emoji under **Settings → My emoji packs**, so they also work in other apps that read Bluemoji.

The name continues the mineral theme: a geode is a plain-looking rock that opens up to a cavity full of crystals. A ZIP is much the same, a plain file that opens up to a pile of small, shiny images.

Try it at [croft.click/geode](https://croft.click/geode), part of the [croft.click](/projects/croft-click) toolkit. Source: [`packages/geode`](https://github.com/ewanc26/pkgs/tree/main/packages/geode) (CLI and library) and [`packages/geode-web`](https://github.com/ewanc26/pkgs/tree/main/packages/geode-web) (web app) in the [`@ewanc26/pkgs`](/projects/pkgs) monorepo.

## Usage Options

**Web interface**: open [croft.click/geode](https://croft.click/geode), sign in with AT Protocol OAuth, choose the ZIP, check the emoji and their names, and import. The ZIP is read in your browser; the images go only to your own PDS.

**CLI**: `@ewanc26/geode` on npm, for the terminal, scripts or very large packs.

## Web Interface

The import page walks through four steps:

1. **Sign in**: through AT Protocol OAuth. Geode never sees your password.
2. **ZIP**: choose the file. It is read in the browser, and anything that can't be imported is listed with the reason.
3. **Review**: a grid of every emoji with its name, plus the pack name, an optional description, an optional name prefix and whether to replace emoji you already have. The plan updates as you change them.
4. **Import**: writes the emoji and the pack, with progress and a way to stop part way.

## What goes in the ZIP

- **Images**: PNG, WebP or GIF, up to 128 KB each (Colibri's limit). Files need a `.png`, `.apng`, `.gif` or `.webp` extension, and their real type is then checked from their bytes. Square images work best.
- **Names** come from file names: lowercased, with anything other than letters, digits and underscores turned into `_`, and cut to 32 characters. `Party Parrot.gif` becomes `:party_parrot:`. If two files end up with the same name, the later one gets a suffix (`party_parrot_2`).
- **Folders** are fine; images at any depth are imported. `__MACOSX`, `._*`, `.DS_Store` and `Thumbs.db` files are ignored, and anything else is skipped and listed.
- **The pack name** defaults to the ZIP's file name (`blob-cats.zip` becomes "blob cats"), up to 64 characters. The description can be up to 300 characters.

## CLI

### Install

```bash
pnpm add -g @ewanc26/geode
# or run it without installing
pnpm dlx @ewanc26/geode --help
```

### Quick Start

```bash
# Sign in once (opens your browser)
geode --login --handle you.bsky.social

# See what would happen
geode -i blobcats.zip --dry-run

# Import as a named pack, with every name starting blob_
geode -i blobcats.zip --pack-name "Blob cats" --prefix blob_
```

Run `geode` with no arguments in a terminal to be asked for everything.

### Command Line Options

| Option              | Description                                                                                                |
| ------------------- | ---------------------------------------------------------------------------------------------------------- |
| `--input`, `-i`     | The ZIP (required)                                                                                         |
| `--pack-name`, `-n` | Pack name, up to 64 characters (default: the ZIP's file name)                                              |
| `--description`     | Pack description, up to 300 characters                                                                     |
| `--prefix`          | Put this in front of every emoji name, e.g. `blob_`                                                        |
| `--overwrite`       | Replace emoji you already have under the same name with a different image                                  |
| `--dry-run`         | Show what would be imported without writing anything (still signs in, to compare with the emoji you have) |
| `--yes`, `-y`       | Import without asking first                                                                                |
| `--handle`          | Account to import into. Needed the first time, or when several accounts are signed in                      |
| `--login`           | Sign in through your browser and exit (with `--handle`)                                                    |
| `--logout`          | Forget a saved sign-in                                                                                     |
| `--accounts`        | List signed-in accounts                                                                                    |

## Running it again

An import is safe to repeat, for example after stopping it part way. Geode works out each image's blob CID locally and compares it with the emoji you already have:

- An emoji you already have **with the same image** is kept as it is.
- An emoji you already have **with a different image** under the same name is left alone and reported, unless you choose to overwrite. Use a prefix to import those under other names instead.
- A pack you already have **with the same name** is added to rather than duplicated, and emoji already in it are not added twice.

## Records written

| Collection                  | Key            | Per                                                                             |
| --------------------------- | -------------- | ------------------------------------------------------------------------------- |
| `blue.moji.collection.item` | the emoji name | emoji, with the image as a blob                                                 |
| `blue.moji.packs.pack`      | TID            | pack                                                                            |
| `blue.moji.packs.packitem`  | TID            | emoji in the pack                                                               |
| `click.croft.toolkit.use`   | TID            | import that wrote emoji: only the count and a time, for croft.click usage stats |

Writes are paced to your PDS's rate limits.

Emoji are imported into your own account. Emoji for a Colibri Space (community) are added through Colibri's AppView by members with the **Manage Space** permission, which Geode does not do.

## Using as a Library

The ZIP reading and planning need no Node APIs, so the web app shares them with the CLI:

```typescript
import { EmojiPublisher, planImport, readEmojiArchive } from '@ewanc26/geode';

const archive = await readEmojiArchive(zipBlob, { prefix: 'blob_' });
const publisher = new EmojiPublisher({ session }); // an OAuthSession
const plan = planImport(archive.emojis, await publisher.readExisting(), session.did, {
	packName: 'Blob cats'
});
const result = await publisher.run(plan);
```

## Development

All commands run from the `pkgs` root:

```bash
pnpm --filter @ewanc26/geode build        # Build
pnpm --filter @ewanc26/geode type-check   # Type checking
pnpm --filter @ewanc26/geode test         # Tests

# Web frontend
pnpm --filter @ewanc26/geode-web dev      # Dev server at http://127.0.0.1:5177/geode
pnpm --filter @ewanc26/geode-web build    # Build for deployment
```

## Licence

AGPL-3.0-only.
