# Installation

## Client requirements

A prebuilt Crest Player executable requires the following on the client computer:

- `yt-dlp` on `PATH` for YouTube search, stream resolution, downloads, captions,
  and autoplay recommendations;
- FFmpeg on `PATH`, including both `ffmpeg` and `ffplay`;
- a terminal with ANSI color, Unicode, and true-color support;
- internet access for YouTube streaming and online lyrics; and
- write access to the current user's configuration and Music directories.

Rust, Cargo, Git, and platform compiler tools are required only to build from
source. Previously downloaded songs can play without internet access, although
online lyrics and uncached video may be unavailable.

## Arch Linux

Install runtime and build dependencies:

```sh
sudo pacman -S --needed rust cargo git yt-dlp ffmpeg
git clone https://github.com/ArvalCode/crest-player.git
cd crest-player
cargo build --release
./target/release/crest-player
```

For an optional system-wide installation:

```sh
sudo install -Dm755 target/release/crest-player /usr/local/bin/crest-player
```

## Linux application launcher

After building—or after placing a prebuilt executable in its permanent
location—install the per-user launcher without `sudo`:

```sh
./target/release/crest-player --install-desktop
```

This creates a launcher, desktop entry, and icon under `~/.local`. It gives
Crest Player its own application-menu entry and icon, but the Ratatui interface
still runs inside a terminal window; Crest Player is not currently a native GUI.

The launcher stores the executable's absolute path. If the executable is moved
or deleted, run `--install-desktop` again from its new permanent location. If the
menu entry does not appear immediately, log out and back in once.

The repository includes an Arch `crest-player-git` PKGBUILD under `packaging/arch/crest-player-git`. It builds from the latest Git revision with a locked Cargo dependency graph. AUR publication may not yet be available.

## Ubuntu or Debian

```sh
sudo apt update
sudo apt install git cargo rustc yt-dlp ffmpeg
git clone https://github.com/ArvalCode/crest-player.git
cd crest-player
cargo build --release
./target/release/crest-player
```

## Windows

Install Microsoft C++ Build Tools with **Desktop development with C++**, then run in PowerShell:

```powershell
winget install --id Rustlang.Rustup --exact
winget install --id Git.Git --exact
winget install yt-dlp
winget install --id Gyan.FFmpeg --exact
```

Restart PowerShell, then:

```powershell
git clone https://github.com/ArvalCode/crest-player.git
Set-Location crest-player
cargo build --release
.\target\release\crest-player.exe
```

Windows Terminal is recommended. Native Windows supports search, playback, downloads, video, seeking, and skipping. Pause/resume with `Ctrl+P` depends on Unix signals and currently works under Linux or WSL, not native Windows.

## Verify dependencies

```sh
rustc --version
cargo --version
yt-dlp --version
ffmpeg -version
ffplay -version
```

See [[Troubleshooting]] if a dependency is installed but not found.
