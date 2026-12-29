# atlas-010-adlplug

**Brass registers** · Play OPL brass, percussion and FM patch banks.

![Atlas 010 Brass registers CLAP editor with Ratio, Index, Feedback and Brass controls](docs/screenshot.png)

[More in FM and chiptune](https://github.com/offlineartisan/gedk-atlas#fm-and-chiptune) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [jpcima/ADLplug](https://github.com/jpcima/ADLplug) (BSL-1.0) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — OPL3 & OPN2 FM chip synthesizer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-010-adlplug/releases) page:

- **Linux (`x86_64`)**: `atlas-010-adlplug-linux-x86_64.clap.tar.gz` — extract `atlas-010-adlplug.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-010-adlplug-macos-arm64.clap.tar.gz` — extract `atlas-010-adlplug.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=10 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_010_adlplug.so` to `atlas-010-adlplug.clap`.
On macOS, package `target/release/libatlas_010_adlplug.dylib` into `atlas-010-adlplug.clap/Contents/MacOS/atlas-010-adlplug`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
