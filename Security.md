# Security

## Threat model

Crest Player consumes data controlled by remote services and by files in the
local user profile. YouTube titles, identifiers, stream URLs, captions, LRCLIB
lyrics, subprocess output, `.crestvid` caches, wallpaper data, settings, and the
library index are treated as potentially malformed or malicious.

The application aims to prevent those inputs from becoming terminal commands,
shell commands, arbitrary filesystem paths, unintended deletion targets, or
unbounded memory allocations. It does not claim to sandbox FFmpeg, `ffplay`,
`yt-dlp`, the operating system, or another process already running as the same
user.

## Defenses at each trust boundary

### Terminal and visual output

Remote and persisted display text is sanitized before rendering. Control
characters—including escape sequences that could issue terminal commands—are
removed. Unicode bidirectional override and isolate characters are also removed
to reduce visual spoofing of titles and paths. Titles and lyric lines are
bounded in length before reaching the interface.

This specifically limits attacks such as a malicious title containing an OSC
clipboard command, forged terminal output, hidden direction changes, or an
extremely large display string.

### External command execution

Crest Player starts `yt-dlp`, FFmpeg, `ffplay`, `ffprobe`, and platform helpers
with Rust's structured process API. Remote titles, IDs, URLs, and paths are
passed as individual arguments; they are not concatenated into a shell command.
Shell metacharacters in remote content therefore do not gain shell semantics.

Tool discovery ignores empty and relative `PATH` entries. It searches only
absolute `PATH` directories and canonicalizes the selected executable. This
prevents a program named `ffmpeg` or `yt-dlp` planted in Crest Player's current
working directory from being selected through `PATH=.` or an empty path entry.

This is not executable-signature verification. A malicious binary placed in a
trusted-looking absolute `PATH` directory can still run. Users should install
dependencies from trusted packages and restrict write access to those
directories.

### Identifiers and network media

YouTube identifiers must be 6–32 characters and contain only ASCII letters,
digits, `_`, or `-`. This rejects path traversal, query-string injection, and
playlist fragments where a single video ID is expected.

Resolved media URLs must:

- parse as a URL;
- use only HTTP or HTTPS;
- contain a host; and
- contain no embedded username or password.

Consequently, a remote resolver response cannot redirect the media-player path
into `file:`, another local-resource scheme, or a credential-bearing authority.
HTTPS transport protects data in transit when the contacted service and local
certificate trust store are trustworthy; it does not make the remote media
itself trustworthy.

### Filenames and filesystem containment

An untrusted media title is converted to one filename component. Directory
separators and platform-sensitive punctuation are replaced, repeated spaces are
collapsed, leading/trailing dots and spaces are removed, and the stem is capped
at 120 characters. The joined download path is then checked to contain only a
normal component beneath the selected Music directory.

These checks prevent titles such as `../../file`, Windows drive paths, or names
containing separators from choosing an arbitrary download destination.

### Bounded parsing and memory use

Inputs are rejected when they exceed their applicable safety limit. Current
boundaries include:

| Input or buffer | Limit |
| --- | ---: |
| Search/recommendation/caption metadata | 8 MiB |
| Lyrics response or extracted lyrics | 4 MiB |
| Settings file | 1 MiB |
| Library index | 16 MiB |
| Wallpaper data | 64 MiB plus its header |
| Live decode-ahead frames | 64 MiB and about 10 seconds |
| Retained video history | 64 MiB and about 10 seconds |
| Cache dimension | 4096 pixels per axis |
| Decoded or compressed legacy cache frame | 64 MiB |
| Legacy cache frame count | 1,000,000 |

Subprocesses whose captured output exceeds a limit are terminated and reaped.
HTTP bodies are checked by declared length when available and again while being
read. Local persisted files are checked by metadata and by a bounded read. These
controls reduce denial-of-service risk from oversized or deceptively sized
content.

### Deletion and uninstall safety

Before deleting indexed media, Crest Player canonicalizes the Music directory,
the candidate's parent, and an existing candidate. It refuses paths whose parent
is outside Music, whose canonical target escapes Music, or whose target is not a
regular file. Bulk deletion considers only paths explicitly recorded in the
library index; it does not recursively scan the user's Music directory.

The interactive uninstaller recognizes only supported package, system, or
per-user installation locations. It refuses development and unknown copies,
shows the selected scope, and requires the exact confirmation word `REMOVE`.
Application, configuration, and indexed-media removal remain separate choices.

## Behavior after entering the computer environment

Crest Player runs as the account that launched it and inherits that account's
permissions and environment. It does not request elevated privileges during
normal playback, search, streaming, downloads, or desktop integration. Elevation
is used only when the user explicitly chooses removal of a system installation.

The application creates no inbound listener, background daemon, system service,
scheduled task, or Windows registry entry. Network connections are outbound to
YouTube/media hosts and LRCLIB, directly or through the installed media tools.
Child media processes are stopped or allowed to exit with playback; the Linux
launcher may group them in a transient systemd user scope, not a persistent
service.

## Security limitations and client guidance

- Do not run Crest Player as root or Administrator.
- Obtain Crest Player, `yt-dlp`, and FFmpeg from trusted sources and keep them
  updated for upstream security fixes.
- Ensure untrusted users cannot write to directories listed in `PATH`, the Crest
  Player configuration directory, or the Music library directory.
- Treat downloaded MP3 and `.crestvid` files as untrusted media when opening them
  in other applications.
- Use ordinary operating-system account isolation; Crest Player does not isolate
  hostile processes already running under the same account.
- Review deletion confirmations and retain backups of irreplaceable media.

Report suspected vulnerabilities privately to the project maintainer when
possible, including the affected version, platform, reproduction steps, and a
minimal non-sensitive sample.
