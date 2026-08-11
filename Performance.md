# Performance

Crest Player keeps network resolution, downloads, lyrics retrieval, cache construction, recommendation lookup, and video decoding away from the terminal input loop. Rendering is clock-driven and skips stale video frames to protect audio continuity.

## Active-video benchmark

These project measurements were collected August 10, 2026 on an **Intel Core Ultra 9 386H** with 16 logical CPUs. The release build ran in an 80×24 terminal using ASCII Detailed, High color precision, 60 FPS, hardware acceleration, and autoplay. Each result averages 30 samples taken 750 ms apart and includes media child processes. Here, 100% means one fully occupied logical CPU.

| Playback | App | `ffplay` | `ffmpeg` | `yt-dlp` | Combined average | Combined peak | Full-CPU average |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Downloaded MP3 + 8.6 MB `.crestvid` | 1.18% | 1.01% | 22.25% | 0.00% | **24.44%** | 28.92% | **1.53%** |
| Streamed song + live video | 1.01% | 1.05% | 18.13% | 6.44% | **26.63%** | 115.72% | **1.66%** |

The downloaded run used **Liza – PARALLEL feat. 7**. The streamed run used **Daft Punk – One More Time**. The streaming peak occurred during URL resolution and prebuffering rather than sustained playback. GPU utilization was not measured.

Results vary with terminal dimensions, renderer, network conditions, FFmpeg build, and hardware. These figures are a measured reference, not a performance guarantee.

## Efficiency mechanisms

- bounded decode-ahead and history buffers;
- audio-clock presentation and late-frame dropping;
- synchronized terminal updates;
- a reusable 1 MiB buffered terminal writer;
- adaptive frame pacing;
- terminal-sized cache resolution; and
- hardware-decode fallback rather than hard failure.
