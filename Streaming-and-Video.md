# Streaming and Video

## Progressive audio

For streamed tracks, Crest Player asks `yt-dlp` for the best audio URL and passes it to `ffplay`. Playback can begin progressively; the application does not first create a complete temporary MP3. Permanent downloads are separate and are started with `Ctrl+L`.

The resolved stream also includes YouTube's reported track duration. If
`ffplay` exits before playback reaches that duration—even when it returns a
successful exit code—Crest Player treats the exit as an interruption. It shows
**Reconnecting audio...** and resumes the same song from its last known position
instead of advancing the queue. A short pause may be audible while it retries.
The next queued song starts only after the current track reaches its expected
end.

## Bounded video pipeline

Video decoding begins with audio playback, before the Ambient view is visible. A background FFmpeg worker:

- decodes as much as ten seconds ahead;
- retains approximately ten seconds of recent frames for backward seeking;
- bounds each side of the frame buffer to 64 MiB;
- timestamps frames against the audio clock;
- drops obsolete frames instead of rendering a catch-up burst; and
- waits to present frames that are ahead of the audio clock.

This design avoids full-video buffering and protects audio continuity when the terminal cannot draw every frame.

## Presentation controls

Render modes are **ASCII Fast**, **ASCII Detailed**, and **Color Pixels**. Color precision can be lowered to reduce terminal bandwidth. Frame-rate choices are 15, 24, 30, 60, and **AUTO**; AUTO begins at 30 FPS and adapts to measured render cost.

Optional hardware decoding is attempted first when enabled, with automatic software fallback. Software FFmpeg decoding may use available CPU threads.

## Smoothness tips

- Use a GPU-accelerated terminal such as Kitty.
- Start with AUTO or 30 FPS and ASCII Fast.
- Reduce color precision if terminal output is the bottleneck.
- Increase terminal font size to reduce the number of rendered cells.
- Enable hardware acceleration if supported and stable on the system.

Video quality is not reduced for streamed audio: the audio stream is selected independently. Visual settings affect terminal video presentation, not audio encoding quality.
