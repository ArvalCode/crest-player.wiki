# Architecture and Development

Crest Player is a Rust terminal application built with Ratatui and Crossterm. FFmpeg/`ffplay` handle media processing and playback; `yt-dlp` handles YouTube search and stream resolution.

## Source map

| File | Responsibility |
| --- | --- |
| `src/main.rs` | Event loop, background-job integration, input routing, frame pacing |
| `src/app.rs` | Application state, settings persistence, library ownership/deletion |
| `src/player.rs` | Audio process, queue progression, seeking, playback clock |
| `src/search.rs` | YouTube search integration |
| `src/lyrics.rs` | LRCLIB, caption fallback, parsing, synchronization, romaji |
| `src/video_cache.rs` | `.crestvid` encoding, compatibility, embedded lyric extraction |
| `src/video_screensaver.rs` | Decode worker, bounded frame buffers, clocked presentation |
| `src/idle_mode.rs` | Ambient/Cinema stages and terminal video rendering |
| `src/recommendations.rs` | Background YouTube Mix recommendations |
| `src/download_queue_ui.rs` | Temporary active-download panel |
| `src/wallpaper.rs` | Persisted Home wallpaper capture |
| `src/security.rs` | Input sanitization, validation, bounded reads, safe tool resolution |

## Concurrency model

Potentially blocking media and network operations use background threads and channels. The main loop polls completions, updates state, handles keyboard input, and draws only when needed. Queue entries are removed on completion, while cancelled jobs clean up partially created media.

## Build and checks

```sh
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --release --all-features
cargo build --release --locked
```

Runtime integration checks also require current `yt-dlp`, FFmpeg, and a real terminal. CPU or playback benchmarks should record the build type, dimensions, render mode, color precision, FPS, acceleration setting, sample interval, and included child processes.

## Packaging

Arch packaging files live in `packaging/arch/crest-player-git`. Generated `target` contents are ignored and must never be committed. Package builds use the checked-in lockfile and run release tests before installation.

Contributions should avoid blocking the input/render loop, keep buffers bounded, preserve audio-clock authority, and add tests for pure parsing/state behavior where practical.

See [[Security]] before changing subprocess execution, remote parsing, filename
construction, cache limits, library persistence, or deletion behavior. New
untrusted-data paths should preserve structured process arguments, terminal-text
sanitization, explicit resource limits, and filesystem containment.
