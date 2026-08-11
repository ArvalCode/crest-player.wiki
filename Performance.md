# Performance

Crest Player keeps network resolution, downloads, lyrics retrieval, cache construction, recommendation lookup, and video decoding away from the terminal input loop. Rendering is clock-driven and skips stale video frames to protect audio continuity.

## Four-scenario benchmark

These measurements were collected August 11, 2026 on an **Intel Core Ultra 9
386H** with 16 logical CPUs and integrated **Intel Panther Lake Xe graphics**. A
release build ran in a dedicated 80×24 Kitty window using ASCII Detailed, High
color precision, fixed 60 FPS, hardware acceleration, lyrics disabled, and
autoplay disabled. Each result averages 20 one-second steady-state samples after
a 12-second warm-up.

Audio-only cases stayed on Home with video disabled. Audio+video cases kept the
active video view visible. CPU includes Crest Player and its media descendants;
100% is one logical CPU. GPU is summed Xe engine busy reported by `gputop` for
the dedicated Kitty window and media processes.

| Scenario | App CPU | `ffplay` | `ffmpeg` | `yt-dlp` | CPU avg | CPU peak | Full CPU avg | GPU avg | GPU peak | System power |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Downloaded audio only | 1.25% | 1.30% | 0.00% | 0.00% | **2.55%** | 4.00% | **0.16%** | 4.85% | 12.20% | 6.151 W |
| Streamed audio only | 1.40% | 1.55% | 0.00% | 0.00% | **2.95%** | 4.00% | **0.18%** | 4.17% | 10.60% | 6.144 W |
| Downloaded audio + cached video | 2.30% | 1.55% | 15.85% | 0.00% | **19.70%** | 22.00% | **1.23%** | 4.41% | 6.60% | 6.144 W |
| Streamed audio + live video | 2.20% | 2.20% | 62.00% | 0.00% | **66.40%** | 85.00% | **4.15%** | 4.13% | 12.50% | 6.135 W |

Downloaded runs used **Liza – PARALLEL feat. 7** and its 8.6 MB cache. Streamed
runs used **IZA – Brisa**. URL resolution finished before sampling, explaining
the zero steady-state `yt-dlp` value.

Power is whole-system battery draw from `BAT0/power_now`, not application-only
wattage. A matching idle sample averaged **6.145 W**. Because this sensor is
heavily smoothed and every workload fell within 0.016 W of idle, the run does not
show a meaningful scenario-level power difference. GPU values include terminal
rendering; system power also includes compositor, display, and background costs.
Results vary with terminal, display brightness, background activity, network,
drivers, FFmpeg, and hardware.

## Efficiency mechanisms

- bounded decode-ahead and history buffers;
- audio-clock presentation and late-frame dropping;
- synchronized terminal updates;
- a reusable 1 MiB buffered terminal writer;
- adaptive frame pacing;
- terminal-sized cache resolution; and
- hardware-decode fallback rather than hard failure.
