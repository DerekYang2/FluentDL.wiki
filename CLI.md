`fluentdl-cli` is the cross-platform headless command-line interface for FluentDL. It runs on Windows, Linux, and macOS (x64 and ARM64) using the same `FluentDL.Core` and `FluentDL.Sources` engine as the desktop app.

**Contents**
- [1. Installing](#1-installing)
- [2. Sign-in and settings](#2-sign-in-and-settings)
- [3. Common commands](#3-common-commands)
- [4. Scripting and AI agents](#4-scripting-and-ai-agents)

# 1. Installing

Download the self-contained archive for your platform from [Releases](https://github.com/DerekYang2/FluentDL/releases) (look for `cli-v*` releases):

| Platform | Archive |
| --- | --- |
| Windows x64 / ARM64 | `fluentdl-cli-<version>-win-x64.zip` / `win-arm64.zip` |
| Linux x64 / ARM64 | `fluentdl-cli-<version>-linux-x64.tar.gz` / `linux-arm64.tar.gz` |
| macOS Apple silicon / Intel | `fluentdl-cli-<version>-osx-arm64.tar.gz` / `osx-x64.tar.gz` |

No .NET runtime installation is required. Release archives bundle our minimal audio-only [FFmpeg](https://github.com/DerekYang2/ffmpeg-audio) build (Windows in `0.1.0`; all six platforms starting after `0.1.0`). Install `yt-dlp` on `PATH` if you want YouTube streams.

### Windows via Winget (from the release manifest)

Until the official `microsoft/winget-pkgs` submission is merged, enable local manifests once in an Administrator PowerShell:

```powershell
winget settings --enable LocalManifestFiles
```

Then install `0.1.0` from a normal PowerShell window:

```powershell
$d = "$env:TEMP\fluentdl-cli-winget"; Invoke-WebRequest "https://github.com/DerekYang2/FluentDL/releases/download/cli-v0.1.0/fluentdl-cli-0.1.0-winget-manifest.zip" -OutFile "$d.zip"; Expand-Archive "$d.zip" $d -Force; winget install --manifest $d; Remove-Item -Recurse -Force $d, "$d.zip"
```

Winget adds `fluentdl-cli` directly to `PATH`.

### macOS note

macOS builds are not notarized. If Gatekeeper blocks `fluentdl-cli` after a browser download, clear the quarantine attribute on the extracted folder:

```bash
xattr -dr com.apple.quarantine ./fluentdl-cli-<version>-osx-arm64
```

# 2. Sign-in and settings

On Windows, `fluentdl-cli` automatically reads FluentDL Desktop's saved sign-ins read-only and overlays any CLI settings on top in memory.

For standalone setups (or Linux and macOS), configure sign-ins with `config set` (use `--stdin` to keep secrets out of shell history) and `auth login`:

```bash
# Token / API key sources
fluentdl-cli config set deezer-arl --stdin
fluentdl-cli config set qobuz-user-id <id>
fluentdl-cli config set qobuz-auth-token --stdin
fluentdl-cli config set download-dir ~/Music

# Interactive OAuth sign-in
fluentdl-cli auth login tidal
fluentdl-cli auth login spotify

# Verify what is configured (booleans only, no secrets)
fluentdl-cli auth status
fluentdl-cli check-settings
```

CLI settings live in:
- **Windows:** `%APPDATA%\fluentdl-cli\settings.json` (OAuth sessions encrypted with Windows DPAPI)
- **macOS:** `~/Library/Application Support/fluentdl-cli/settings.json` (mode `0600`)
- **Linux:** `$XDG_CONFIG_HOME/fluentdl-cli/settings.json` or `~/.config/fluentdl-cli/settings.json` (mode `0600`)

You can also override any setting for one run without writing to disk via `FLUENTDL_*` environment variables (`fluentdl-cli --help` lists all 12 variables).

# 3. Common commands

```bash
# Search and match tracks
fluentdl-cli search "Rush Over Me" --sources qobuz,tidal,deezer,youtube
fluentdl-cli match --title "Rush Over Me" --artist "Seven Lions" --isrc TCACS1613932

# Download by track, album, or playlist URL
fluentdl-cli download "https://open.spotify.com/track/4cOdK2wGLETKBW3PvgPWqT" --out ~/Music
fluentdl-cli download "https://open.spotify.com/album/4aawyAB9vmqN3uQ7FjRGTy" --out ~/Music
fluentdl-cli download "https://open.spotify.com/playlist/37i9dQZF1DXcBWIGoYBM5M" --out ~/Music

# Preview matches without writing files
fluentdl-cli download "https://open.spotify.com/track/4cOdK2wGLETKBW3PvgPWqT" --dry-run

# Download by title and artist, or by ISRC
fluentdl-cli download --title "Rush Over Me" --artist "Seven Lions" --out ~/Music
fluentdl-cli download --isrc TCACS1613932 --out ~/Music

# List owned playlists or export tracks from a playlist URL
fluentdl-cli playlists list
fluentdl-cli playlists tracks --url "https://open.spotify.com/playlist/37i9dQZF1DXcBWIGoYBM5M"
```

Useful `download` flags:
- `--sources qobuz,tidal,deezer` (default order; add `youtube` for fallback)
- `--quality lossless|mp3` (default `lossless`; pass `--allow-lossy` to permit lossy fallback)
- `--strict-isrc` (require exact ISRC matches)
- `--input tracks.json` (read a saved JSON batch file instead of stdin)

# 4. Scripting and AI agents

`download`, `stream`, `match`, and `playlists tracks` accept JSON on stdin and emit compact JSON or JSON Lines (JSONL) on stdout for scripts, automation, and AI agents.

An agent skill file is included in the repository at [`FluentDL.Cli/SKILL.md`](https://github.com/DerekYang2/FluentDL/blob/master/FluentDL.Cli/SKILL.md) so AI coding agents can use `fluentdl-cli` directly.
