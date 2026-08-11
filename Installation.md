# Installation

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
