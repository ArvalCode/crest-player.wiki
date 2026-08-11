# Settings and Data

Settings include lyrics, live synchronization, Japanese pronunciation/romaji, video presentation, render mode, color precision, frame rate, hardware acceleration, autoplay, Home wallpaper reset, active-download cancellation, and deletion of app-tracked media.

## Linux locations

| Data | Typical location |
| --- | --- |
| Settings | `~/.config/crest-player/settings.json` |
| Home wallpaper | `~/.config/crest-player/home-wallpaper.rgb` |
| Downloaded MP3 files | The current user's Music directory |
| Video caches | Beside each MP3, with the `.crestvid` extension |
| Library index | `ytmusic_library.csv` in the Music directory |

`XDG_CONFIG_HOME` and the operating system's standard audio directory can change these locations.

## Windows locations

| Data | Typical location |
| --- | --- |
| Settings | `%APPDATA%\crest-player\settings.json` |
| Home wallpaper | `%APPDATA%\crest-player\home-wallpaper.rgb` |
| Downloads and library index | The current user's Music directory |

## Safe deletion behavior

Deleting one library entry removes its MP3 and same-name `.crestvid` cache. **Delete All Songs/Videos** only targets paths explicitly recorded in Crest Player's library index; it does not scan and erase unrelated music files. Review the selected action before confirming because media-file deletion is permanent.

## Storage calculation

Run `crest-player --storage` to show the executable, shared runtime packages,
downloaded music, video caches, and combined total. On Arch Linux, the command
reads the installed package database and follows the deduplicated recursive
dependency graph for FFmpeg, `ffplay`, `yt-dlp`, and Crest Player's native shared
libraries. The application-and-runtime subtotal is included in the overall
total.

Runtime packages are shared system components and may already support other
applications. The reported package closure represents the complete installed
environment footprint, not necessarily space installed exclusively for Crest
Player. When package metadata is unavailable on a platform, the command marks
runtime-package storage as unavailable rather than presenting the executable as
the complete application size.

Example from the Arch benchmark system:

```text
Crest Player storage

Application executable: 24.03 MiB
Shared runtime packages: 856.81 MiB across 207 package(s)
Application + runtime:  880.84 MiB
Downloaded music:      16.84 MiB across 6 file(s)
Downloaded video:      81.33 MiB across 6 file(s)
Music + video total:   98.17 MiB
Overall total:         979.00 MiB
```

The complete runtime environment on that system is approximately 881 MiB before
downloaded media, despite the Crest Player executable itself being about 24 MiB.
Exact totals vary with the platform, package versions, FFmpeg feature set, and
dependencies already installed for other software.

## Network access

Crest Player uses YouTube/`yt-dlp` for search and media resolution, LRCLIB for lyrics, and YouTube captions as a lyrics fallback. Downloaded caches can provide embedded lyrics without another lyrics request.
