# Troubleshooting

## `yt-dlp`, `ffmpeg`, or `ffplay` is not found

Confirm each executable is on `PATH`:

```sh
yt-dlp --version
ffmpeg -version
ffplay -version
```

Restart the terminal after installing dependencies, especially on Windows.

## Video stutters but audio continues

Use AUTO or 30 FPS, switch to ASCII Fast, lower color precision, increase terminal font size, or try a GPU-accelerated terminal. Crest Player deliberately drops late frames instead of forcing audio to wait.

## Hardware decoding fails

Crest Player automatically retries software decoding. If a driver repeatedly causes delays, disable hardware acceleration in Settings.

## Lyrics are plain or unavailable

LRCLIB is tried first, followed by YouTube captions. Some tracks have neither synchronized lyrics nor usable captions. Plain lyrics can still display, but genuine line synchronization is marked separately.

## A stream or search fails

Update `yt-dlp`, verify network connectivity, then retry. YouTube changes can temporarily break older `yt-dlp` releases.

## A song pauses and shows `Reconnecting audio...`

The audio stream ended before the duration reported by YouTube. Leave Crest
Player running: it retries the same track from its last known position and does
not consume the next queue entry. Check the network connection and update
`yt-dlp` if reconnection repeatedly fails.

## The Linux application launcher no longer opens Crest Player

The per-user launcher records the executable's absolute path. If the binary was
moved, rebuilt elsewhere, or deleted, run `crest-player --install-desktop` from
its new permanent location. The launcher intentionally opens a terminal because
the current interface is terminal-native.

## Download Queue disappeared

This is expected when the final active job completes. Each completed item is removed automatically, and the entire panel is hidden when the queue is empty.

## Pause does not work on native Windows

`Ctrl+P` currently relies on Unix process signals. Use WSL for this behavior; other native Windows playback controls remain available.

## A downloaded track is missing

The library index can remember a path whose file was removed outside Crest Player. Verify the Music directory and `ytmusic_library.csv`. App deletion treats already-missing tracked files as absent rather than deleting unrelated files.

When reporting a bug, include the operating system, terminal, command used to build, relevant settings, and whether the problem affects streamed media, downloaded media, or both.
