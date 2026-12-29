# atlas-086-darvaza

**Closing gate** · Gate a signal into a detuned granular tail.

![Atlas 086 Closing gate Darkroom CLAP editor with Rate, Threshold, Twist and Floor controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [igorski/darvaza](https://github.com/igorski/darvaza) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Darkroom UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Tempo-synced multichannel gate with twist on close

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-086-darvaza/releases) page:

- **Linux (`x86_64`)**: `atlas-086-darvaza-linux-x86_64.clap.tar.gz` — extract `atlas-086-darvaza.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-086-darvaza-macos-arm64.clap.tar.gz` — extract `atlas-086-darvaza.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Darkroom** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
