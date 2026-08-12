# Crestvid Format

A `.crestvid` file is Crest Player's reusable video-and-lyrics sidecar for a downloaded song. It is stored beside the song's MP3 and shares the same filename stem:

```text
Music/
├── Example Song_ytmusic.mp3       # audio
└── Example Song_ytmusic.crestvid  # terminal video + optional lyrics
```

Audio is deliberately not stored in the `.crestvid` file. Crest Player plays the MP3 and uses the sidecar only to render synchronized terminal video and retrieve embedded lyrics.

## At a glance

```mermaid
flowchart LR
    Y[YouTube video] -->|yt-dlp| T[temporary video.cache]
    L[Lyrics or captions] -->|WebVTT staging file| F
    T --> F[FFmpeg cache builder]
    F -->|H.264 video| P[.crestvid.part]
    F -->|optional SRT subtitle track| P
    P -->|atomic rename after validation| C[Song_ytmusic.crestvid]
    C --> V[FFmpeg frame decoder]
    V --> R[terminal RGB renderer]
    C --> X[embedded lyric reader]
    M[Song_ytmusic.mp3] --> A[ffplay audio]
    A -. synchronized by playback position .-> R
```

## Current format: V3

New caches use a standard **Matroska container** with a `.crestvid` extension. The extension identifies the file as Crest Player-owned media; it does not introduce a new container grammar. Standard tools such as `ffprobe` can inspect it.

### Tracks

| Track | Codec | Required | Purpose |
|---|---|---:|---|
| Video | H.264 (`libx264`) | Yes | Frames decoded and converted to RGB for terminal rendering |
| Subtitles | SRT in Matroska | No | Embedded synchronized or fallback-timed lyrics |
| Audio | None | — | Audio remains in the matching MP3 |

When a subtitle track exists, it has the title `Crest Lyrics` and a `crest_synced` metadata value:

- `1` means the lyric timestamps are genuinely synchronized.
- `0` means Crest Player generated fallback timing for plain lyrics.

### Encoding profile

The cache builder applies this profile:

- H.264 video through `libx264`
- 700 kbps target bitrate and 900 kbps maximum bitrate
- 1,400 kbps rate-control buffer
- YUV 4:2:0 pixel format (`yuv420p`)
- `slow` encoder preset with `fastdecode` tuning
- no B-frames
- fixed keyframes every ten seconds
- Lanczos scaling with black padding to the selected cache dimensions
- source aspect ratio preserved
- source audio discarded

Ten-second keyframe boundaries bound the amount of decoding required after a seek. Disabling B-frames and using `fastdecode` also reduces playback-side work. The slower encoding preset is acceptable because the cache is built once and reused.

At the target bitrate, a four-minute cache is commonly around 20–27 MB. Actual size varies with duration, source complexity, chosen dimensions, and metadata.

## Creation pipeline

The permanent-download path performs these steps:

1. Download and convert the song audio to `<name>_ytmusic.mp3`.
2. If video caching is enabled, download a video stream of at most 720p to `<name>_ytmusic.video.cache`.
3. Fetch lyrics, falling back to video captions when necessary.
4. Convert lyrics to a temporary WebVTT file when lyrics are available.
5. Run FFmpeg to scale, pad, and encode the video and optionally mux the lyrics.
6. Write the result to `<name>_ytmusic.crestvid.part`.
7. Confirm that FFmpeg succeeded and that the temporary file is nonempty.
8. Atomically rename the `.part` file to `<name>_ytmusic.crestvid`.
9. Remove the temporary video and lyric files.

Writing to `.part` first prevents an interrupted build from being mistaken for a complete cache. On failure, Crest Player removes both the partial output and any final cache path created during the failed attempt.

## Playback

During playback, Crest Player locates the sidecar by replacing the MP3 extension with `.crestvid`. A background FFmpeg worker:

1. seeks near the current audio position;
2. decodes the H.264 stream to raw RGB frames;
3. buffers a bounded window of frames;
4. presents frames according to the MP3 playback position; and
5. drops late frames rather than allowing video to delay audio.

Embedded subtitles are checked before Crest Player requests lyrics from the network. This makes downloaded tracks capable of carrying their lyric data offline.

## Legacy formats: V1 and V2

Crest Player can still read its earlier custom indexed formats. New downloads do not create them.

All multibyte integers in these formats are little-endian.

### Shared header

```text
Offset  Size  Field
0       8     Magic: "CRESTV1\0" or "CRESTV2\0"
8       2     Width (u16)
10      2     Height (u16)
12      2     Frames per second (u16)
14      8     Frame count (u64)
22      ...   Frame records
```

Each decoded frame contains `width × height × 3` bytes of RGB data.

### V1 frame record

```text
4 bytes   zstd-compressed payload length (u32)
N bytes   independently compressed full RGB frame
```

Every V1 frame is effectively a keyframe and can be decoded independently.

### V2 frame record

```text
1 byte    keyframe flag: zero = delta, nonzero = keyframe
4 bytes   zstd-compressed payload length (u32)
N bytes   compressed RGB keyframe or byte-delta frame
```

A V2 keyframe contains a complete RGB frame. A delta frame is reconstructed by wrapping byte-wise addition of its decoded payload to the preceding reconstructed frame. Seeking starts at the nearest keyframe at or before the requested frame and applies subsequent deltas.

## Validation and safety limits

The legacy reader rejects malformed caches before allocating or decoding large payloads. Current limits include:

- dimensions from 1 through 4,096 pixels per axis;
- frame rates from 1 through 120 FPS;
- at most 1,000,000 frames;
- at most 64 MiB of decoded RGB data per frame;
- at most 64 MiB per compressed legacy frame; and
- frame records that extend beyond the actual file size.

V3 processing is delegated to FFmpeg, while file deletion remains limited to `.crestvid` paths recorded alongside tracks in Crest Player's library index.

## Inspecting a cache

Use FFprobe to inspect a current V3 cache:

```sh
ffprobe -hide_banner "$HOME/Music/Example Song_ytmusic.crestvid"
```

To list only its streams and metadata:

```sh
ffprobe -v error -show_streams -of json \
  "$HOME/Music/Example Song_ytmusic.crestvid"
```

`ffprobe` will not recognize legacy V1/V2 files because those use Crest Player's custom binary layout.

## Compatibility summary

| Version | Container/layout | Video representation | Lyrics | Created today? |
|---|---|---|---|---:|
| V1 | Custom indexed binary | Full RGB frames compressed independently with zstd | No | No |
| V2 | Custom indexed binary | zstd-compressed RGB keyframes and byte deltas | No | No |
| V3 | Matroska | H.264 video | Optional embedded subtitle track | Yes |

Removing a downloaded library track through Crest Player also removes its matching `.crestvid` sidecar.
