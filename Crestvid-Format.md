# Crestvid Format

A `.crestvid` file is a reusable video sidecar for a downloaded MP3. Current caches are Matroska containers optimized for terminal-sized video; the MP3 remains separate, so audio is not duplicated.

## Current encoding profile

- H.264 video through `libx264`
- 700 kbps target bitrate, 900 kbps maximum
- 1,400 kbps rate-control buffer
- YUV420 pixel format
- Lanczos scaling and padding to the terminal-oriented cache resolution
- `slow` encoder preset with `fastdecode` tuning
- no B-frames
- ten-second fixed keyframe boundaries
- embedded SRT lyric stream when lyrics are available

At the target bitrate, a four-minute cache is commonly around 20–27 MB, but duration, source complexity, terminal dimensions, and metadata affect the final size. Existing measured media may be smaller.

## Lyrics

Synchronized lyrics are written with timestamps. Plain lyrics receive fallback timing and are marked as unsynchronized. Japanese romaji is included when available. Playback checks the embedded subtitle stream before requesting lyrics from the network. Text subtitles add little compared with video data.

## Smooth decode design

The ten-second GOP bounds seek work, while zero B-frames and `fastdecode` reduce playback-side decode complexity. Encoding uses the slower preset and all available FFmpeg threads because this one-time processing improves compression without adding playback cost.

## Compatibility

Crest Player still recognizes older V1/V2 indexed zstd cache files. New downloads use the Matroska/H.264 design. Removing a downloaded library track also removes its corresponding `.crestvid` file.
