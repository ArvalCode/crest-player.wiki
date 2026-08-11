# Crest Player

Crest Player is a Rust terminal music player that searches YouTube, progressively streams audio, manages a local downloaded library, displays synchronized lyrics, and renders music videos as ASCII or true-color terminal graphics.

## Highlights

- Responsive search, streaming, and downloads that run outside the input loop
- A temporary Download Queue panel while permanent downloads are active
- Progressive streamed playback without first downloading an entire MP3
- Compact `.crestvid` video caches with embedded lyrics
- ASCII Fast, ASCII Detailed, and Color Pixels video modes
- Fixed 15/24/30/60 FPS or adaptive AUTO rendering
- Ten seconds of video decode-ahead and ten seconds of retained history
- Optional hardware decoding with automatic software fallback
- YouTube Mix autoplay that respects manually queued tracks
- Linux and native Windows support

## Start here

- [[Installation]] — dependencies, builds, and platform notes
- [[Using Crest Player]] — modes, controls, queues, and downloads
- [[Settings and Data]] — settings, storage, deletion, and privacy
- [[Security]] — threat model, input defenses, resource limits, and boundaries
- [[Streaming and Video]] — progressive playback and terminal rendering
- [[Crestvid Format]] — cache design, compression, lyrics, and compatibility
- [[Performance]] — optimization design and measured CPU usage
- [[Troubleshooting]] — common playback, display, and dependency issues
- [[Architecture and Development]] — source layout, build checks, and internals

## Requirements

Crest Player requires `yt-dlp` and FFmpeg, including `ffplay`, on `PATH`. It also
needs a color-and-Unicode-capable terminal, network access for streaming and
online lyrics, and write access to the user's configuration and Music
directories. Rust and Cargo are needed only when building from source. A
GPU-accelerated terminal such as Kitty is recommended for the smoothest
high-detail output. See [[Installation]] for platform instructions and desktop
launcher setup.

The project is licensed under the MIT License. Source: [ArvalCode/crest-player](https://github.com/ArvalCode/crest-player).
