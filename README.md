**English** | [Deutsch](README.de.md)

# MuzicStream source “YouTube Music”

A YouTube Music source for [MuzicStream](https://github.com/eierman324/MuzicStream): search, home page, albums, artists, playlists, radio, search suggestions and matching (`lookup`), with the audio **straight from YouTube's player API**. No yt-dlp, Python or bgutil to install. All the code is in [`youtube.rs`](youtube.rs).

**For private self-hosting only.** Using YouTube content through third-party clients may violate YouTube's terms of service. Whoever runs this source is responsible for respecting those terms and does so at their own risk.

## How it gets the audio

The source asks `youtubei/v1/player` as the visionOS, Android VR and TV embed clients. They hand out unciphered audio URLs without a PO token. Before using a URL, the source checks that googlevideo actually serves it, and otherwise tries the next client. The approach is ported from [Riff](https://github.com/rootscripts/riff) (MIT, see [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)).

It depends on YouTube still accepting these clients.

YouTube binds stream URLs to the IP that requested them and often refuses data-center IPs. So the audio is proxied through this source, and it runs best on a normal home internet connection (about 130 kbit/s per listener). It does not run as a Cloudflare Worker.

## Build and run

Needs [Rust](https://rustup.rs).

```bash
cargo run --release   # listens on port 8081
```

Then put an HTTPS reverse proxy in front of it and add the address in MuzicStream under “Sources”.

Tests: `cargo test`.

## Settings

As environment variables, all optional:

| Variable | Meaning |
|---|---|
| `SOURCE_NAME` | Display name (default: “YouTube Music”) |
| `SOURCE_SHORT` | Short name for the badge in song lists, max. 6 characters (default: “YTM”) |
| `SOURCE_CONTACT` | Link to the operator's legal notice/contact |
| `SOURCE_PASSWORD` | Password for the source (empty = open) |
| `SIGNING_SECRET` | Fixed key for signed audio links (otherwise a new one on every start) |
| `PUBLIC_URL` | Public address, if the proxy headers are wrong |
| `PORT` | Port (default: 8081) |

## Diagnosis

`/health` shows uptime and stream stats, including which client served the last URL (`lastClient`) and the last error.

## Shared code

Everything after the line `// ==== SHARED ====` in `youtube.rs` is a copy of the code shared by all sources in [MuzicStream](https://github.com/eierman324/MuzicStream) (`sources/commons`). Don't edit it here; update it from there.
