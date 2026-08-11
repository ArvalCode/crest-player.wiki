# Using Crest Player

At startup, choose normal search/streaming mode or **Downloaded Music Only** mode. Playback and queue progression continue while navigating Home and other application views.

## Controls

| Input | Action |
| --- | --- |
| Arrow keys | Navigate results and library entries |
| `Enter` | Search, play, queue, or activate an option |
| `Backspace` | Remove the previous search character |
| `Ctrl+L` | Permanently download the selected track |
| `Delete` | Delete the selected downloaded track and its cache |
| `Ctrl+P` | Pause or resume |
| `Ctrl+N` | Skip to the next queued track |
| `Alt++` / `Alt+-` | Seek forward/backward five seconds |
| `V` | Toggle the library panel |
| `` ` `` | Capture the current video frame as the Home wallpaper |
| `Esc` | Clear results and return to search |
| `Ctrl+Left Arrow` | Return to Home |
| `Ctrl+Q` | Quit |

The first ordinary input while the screensaver is active wakes it and is consumed. Playback shortcuts remain available during Ambient and Cinema presentation.

## Downloaded-library commands

Enter these commands in **Downloaded Music Only** mode:

| Command | Action |
| --- | --- |
| `:shuffle queue` | Shuffle the existing queue |
| `:shuffle all` | Add every library song and shuffle the result |
| `:clear` | Clear queued tracks without stopping the current song |

## Downloads

`Ctrl+L` starts a permanent MP3 download and, when video is enabled, builds a matching `.crestvid` cache. Work happens in background threads, so the interface remains navigable. Active jobs appear in a lower **Download Queue** panel; completed jobs disappear, and the panel closes when no jobs remain.

See [[Settings and Data]] before using bulk deletion.
