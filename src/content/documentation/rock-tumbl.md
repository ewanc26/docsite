---
title: rock-tumbl
description: Convert a Tumblr blog export into Standard.site documents, and optionally publish them to your PDS.
date: 2026-12-10
tags: [rock-tumbl, atproto, tumblr, standard-site, tools]
draft: false
---

rock-tumbl converts a [Tumblr](https://www.tumblr.com) blog export into [Standard.site](https://standard.site) `site.standard.document` records. It can create the publication record, upload the export's media to your PDS and publish every post, or just write the converted documents to a JSON file.

Try it at [croft.click/rock-tumbl](https://croft.click/rock-tumbl), part of the [croft.click](/projects/croft-click) toolkit. Source: [`packages/rock-tumbl`](https://github.com/ewanc26/pkgs/tree/main/packages/rock-tumbl) (CLI and library) and [`packages/rock-tumbl-web`](https://github.com/ewanc26/pkgs/tree/main/packages/rock-tumbl-web) (web app) in the [`@ewanc26/pkgs`](/projects/pkgs) monorepo.

## Usage Options

**Web interface**: open [croft.click/rock-tumbl](https://croft.click/rock-tumbl), upload the export and add your publication URL or AT URI, then download the documents as JSON or publish them. The export is converted on the server and deleted afterwards.

**CLI**: `@ewanc26/rock-tumbl` on npm. Parsing and conversion happen locally; nothing leaves your machine unless you pass `--publish` (and `--upload-media` for media files).

## Export requirements

Create an export from [Tumblr's export page](https://help.tumblr.com/knowledge-base/export-your-blog/). The download is a ZIP containing `posts.zip`, a `media/` directory and `comments.csv`. rock-tumbl accepts the downloaded ZIP (it descends into the nested `posts.zip` itself), the extracted `posts/` directory, or an extracted outer directory that still contains `posts.zip`.

| Layout       | Detection                                                    | Notes                                                                           |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| `posts-html` | `html/<id>.html` inside `posts.zip` or `posts/html/*.html` | Current export. The HTML cover is the only post data it carries.                |
| `posts-xml`  | `posts/posts.xml`                                            | Older export. Richer metadata; per-post HTML bodies are merged in when present. |

Anything else is rejected with an error rather than producing an empty import.

## CLI

### Install

```bash
pnpm add -g @ewanc26/rock-tumbl
# or run it without installing
pnpm dlx @ewanc26/rock-tumbl --help
```

### Quick Start

```bash
# Preview a conversion without touching the network
rock-tumbl --input tumblr-export.zip --site https://myblog.example --output preview.json

# Sign in once (opens your browser)
rock-tumbl --login --handle you.bsky.social

# Create the publication, upload media and publish everything
rock-tumbl \
  --input tumblr-export.zip \
  --site https://myblog.example \
  --publish \
  --create-publication \
  --publication-name "My Tumblr archive" \
  --upload-media \
  --well-known-out .well-known-site.standard.publication
```

The command prints the new publication AT URI and writes the body to serve from `/.well-known/site.standard.publication` on your domain. To import more posts later, pass that AT URI as `--site` instead of creating another publication.

Run `rock-tumbl` with no arguments in a terminal to be asked for the export, the publication and what to do.

### Command Line Options

| Option                      | Description                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------- |
| `--input`, `-i`             | Tumblr export ZIP or extracted directory (required)                                               |
| `--site`, `-s`              | Publication URL, or an existing publication AT URI, used as the document `site` (required)        |
| `--output`, `-o`            | Write converted documents as JSON to a file                                                       |
| `--dry-run`                 | Preview publishing without writing records (use with `--publish`)                                 |
| `--publish`                 | Publish documents to Standard.site after conversion                                               |
| `--create-publication`      | Create a new `site.standard.publication` record using `--site` as its URL (requires `--publish`) |
| `--publication-name`        | Publication name (required with `--create-publication`)                                           |
| `--publication-description` | Publication description                                                                           |
| `--well-known-out`          | Write the verification body to a file                                                             |
| `--upload-media`            | Upload referenced local media and rewrite document links (requires `--publish`)                   |
| `--max-media-bytes`         | Skip media files larger than this (default 5 MiB)                                                 |
| `--include-private`         | Include private and draft posts (excluded by default)                                             |
| `--handle`                  | Account to publish as. Needed the first time, or when several accounts are signed in              |
| `--login`                   | Sign in through your browser and exit (with `--handle`)                                           |
| `--logout`                  | Forget the saved sign-in                                                                          |

## What is preserved

- Post text, converted to Markdown with headings, emphasis, links, images, lists, blockquotes and code fences. HTML is sanitised against an allow-list first.
- Titles from `posts.xml` or the first heading; otherwise the first line of the post, cut to 80 characters.
- Tags, original publication timestamps, and stable document paths (`/posts/post/<id>`, or the Tumblr slug when `posts.xml` has one).
- Media references. With `--upload-media`, each unique local file is uploaded once and the markup is rewritten to its blob URL.

Re-imports update existing documents rather than duplicating them: each record key comes from the document's path, and publishing uses `putRecord`.

## Known limitations

- Timestamps in HTML-only exports have no offset and are treated as UTC.
- HTML-only exports have no permanent Tumblr permalink.
- Reblog trails, quote, chat, audio and video posts, and comment threads are flattened into markup and text.
- Posts deleted from a later export are not removed from your PDS.

## Privacy

The export holds private media and personal posts: keep it out of version control and delete it when you're done. Publishing sends the converted records, and with `--upload-media` the media, to your own PDS and nowhere else. After publishing, one `click.croft.toolkit.use` record is written to your own repo, holding only the number of documents published and a time, for croft.click usage stats. If you signed in to the CLI before this was added, run `--login` again so the sign-in covers that record.

## Development

All commands run from the `pkgs` root:

```bash
pnpm --filter @ewanc26/rock-tumbl type-check
pnpm --filter @ewanc26/rock-tumbl test

# Web frontend
pnpm --filter @ewanc26/rock-tumbl-web dev
```

## Licence

AGPL-3.0-only.
