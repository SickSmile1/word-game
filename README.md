# Scrabble Project

A multiplayer Scrabble-style word game built with **Godot 4.7** (GDScript),
featuring an AI opponent, save/resume, and peer-to-peer online play.

## Prerequisites

- [Godot 4.7](https://godotengine.org/) — the Makefile defaults to the Flatpak
  binary (`/var/lib/flatpak/exports/bin/org.godotengine.Godot`); override with
  `GODOT=/path/to/godot`.
- [GUT](https://github.com/bitwes/Gut) test addon — already vendored in `addons/gut`.
- Optional: `gdlint` / `gdformat` for linting, [Deno](https://deno.com/) for the
  WebRTC signaling server, Godot **export templates** for web builds, and the
  Android SDK for Android builds.

## Run the game

```bash
make run
# or, without Flatpak:
GODOT=/path/to/godot make run
```

## Tests

```bash
make test
```

Runs the GUT suite headlessly (129 tests).

## Exports

```bash
make web          # HTML5 export -> export/web/
make web-debug    # debug web export
make android      # release APK (requires Android SDK + export presets)
make android-debug
```

Web exports require the matching Godot export templates to be installed in the
editor (Editor → Manage Export Templates).

## Online multiplayer

Peer-to-peer matches use WebRTC; a tiny Deno server brokers the initial
handshake only (no game data). Run it locally:

```bash
make signal-dev
# equivalent to:
# cd tools/webrtc_signaling && deno run --allow-net --unstable-kv server.ts
```

See [`tools/webrtc_signaling/README.md`](tools/webrtc_signaling/README.md) for
the protocol and Deno Deploy instructions.

## Project layout

```
scenes/       Main menu, game, and lobby scenes
scripts/      Game logic, UI, AI, and networking (autoloads in scripts/autoload)
tests/        GUT unit and integration tests
addons/gut/   Test framework
tools/        WebRTC signaling server
export_presets.cfg  Godot export targets (Android, Web)
```

Design and implementation notes live in [`Specifications.md`](Specifications.md)
and [`go_online.md`](go_online.md).

## Clean

```bash
make clean   # remove Android/Web build artifacts
```
