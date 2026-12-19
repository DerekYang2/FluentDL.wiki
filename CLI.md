`fluentdl-cli` is the cross-platform headless command-line interface for FluentDL. It runs on Windows, Linux, and macOS (x64 and ARM64) using the same `FluentDL.Core` and `FluentDL.Sources` engine as the desktop app.

**Contents**
- [1. Installing](#1-installing)
- [2. Sign-in and settings](#2-sign-in-and-settings)
  - [LLM fallback matching](#llm-fallback-matching)
- [3. Common commands](#3-common-commands)
- [4. Scripting and AI agents](#4-scripting-and-ai-agents)

# 1. Installing

### macOS and Linux via Homebrew

Install:

```bash
brew install derekyang2/tap/fluentdl-cli
```

Update:

```bash
brew upgrade fluentdl-cli
```

Homebrew adds `fluentdl-cli` to `PATH` and avoids browser Gatekeeper quarantine on macOS.

### Manual archives (Windows, Linux, macOS)

Download the self-contained archive for your platform from [Releases](https://github.com/DerekYang2/FluentDL/releases) (look for `cli-v*` releases):

| Platform | Archive |
| --- | --- |
| Windows x64 / ARM64 | `fluentdl-cli-<version>-win-x64.zip` / `win-arm64.zip` |
| Linux x64 / ARM64 | `fluentdl-cli-<version>-linux-x64.tar.gz` / `linux-arm64.tar.gz` |
| macOS Apple silicon / Intel | `fluentdl-cli-<version>-osx-arm64.tar.gz` / `osx-x64.tar.gz` |

No .NET runtime installation is required. Release archives bundle our minimal audio-only [FFmpeg](https://github.com/DerekYang2/ffmpeg-audio) build for all six platforms (starting in `0.1.1`; Windows only in `0.1.0`). Install `yt-dlp` on `PATH` if you want YouTube streams.

### Windows via Winget (from the release manifest)

Until the official `microsoft/winget-pkgs` submission is merged, enable local manifests once in an Administrator PowerShell:

```powershell
winget settings --enable LocalManifestFiles
```

Then install `0.1.1` from a normal PowerShell window:

```powershell
$d = "$env:TEMP\fluentdl-cli-winget"; Invoke-WebRequest "https://github.com/DerekYang2/FluentDL/releases/download/cli-v0.1.1/fluentdl-cli-0.1.1-winget-manifest.zip" -OutFile "$d.zip"; Expand-Archive "$d.zip" $d -Force; winget install --manifest $d; Remove-Item -Recurse -Force $d, "$d.zip"
```

Winget adds `fluentdl-cli` directly to `PATH`.

### macOS manual archive note

macOS builds are not notarized. If Gatekeeper blocks `fluentdl-cli` after a browser download (not needed when installing via Homebrew), clear the quarantine attribute on the extracted folder:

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

You can also override any setting for one run without writing to disk via `FLUENTDL_*` environment variables (`fluentdl-cli --help` lists the supported variables).

### LLM fallback matching

LLM fallback matching is optional and off by default. When enabled, `fluentdl-cli` calls an OpenAI-compatible chat completions endpoint only after ISRC and standard metadata matching find no result. It works with `match` and `download` across Qobuz, TIDAL, Deezer, Spotify, and YouTube, and never runs with `--strict-isrc`.

```bash
# Pick a provider preset or pass a full OpenAI-compatible base URL
fluentdl-cli config set llm-match-endpoint groq

# Save the API key without putting it in shell history
fluentdl-cli config set llm-match-api-key --stdin

# List the endpoint's available chat model IDs (JSON output)
fluentdl-cli config models

# Set one model, or an ordered comma-separated list tried top to bottom
fluentdl-cli config set llm-match-model "<primary-model-id>,<fallback-model-id>"

# Enable it and verify readiness
fluentdl-cli config set llm-match-enabled true
fluentdl-cli check-settings --json
```

Endpoint presets are `groq`, `gemini`, `openrouter`, `xai`, `openai`, and `ollama`. You can also pass a full base URL. Remote endpoints require HTTPS and an API key; plain HTTP is allowed only for localhost, so Ollama and LM Studio work without a key. `config set` accepts presets or base URLs; FluentDL adds `/chat/completions` when it calls the endpoint, and `config models` queries the matching `/models` path and filters out non-chat models.

Optional backup provider:

```bash
fluentdl-cli config set llm-match-fallback-endpoint gemini
fluentdl-cli config set llm-match-fallback-api-key --stdin
fluentdl-cli config models --fallback
fluentdl-cli config set llm-match-fallback-model "<backup-model-id>"
```

Models are tried in the order given, and the backup provider takes over when the primary provider fails or hits a rate limit. `check-settings --json` reports `"llmMatching": true` when LLM fallback matching is enabled and at least one provider has a valid endpoint, model, and key (a key is not required for localhost). On Windows, `fluentdl-cli` reads FluentDL Desktop's saved settings, including LLM fallback settings, read-only and overlays CLI settings on top in memory.

Every LLM setting also has an environment variable override for a single run: `FLUENTDL_LLM_MATCH_ENABLED`, `FLUENTDL_LLM_MATCH_ENDPOINT`, `FLUENTDL_LLM_MATCH_MODEL`, `FLUENTDL_LLM_MATCH_API_KEY`, `FLUENTDL_LLM_MATCH_FALLBACK_ENDPOINT`, `FLUENTDL_LLM_MATCH_FALLBACK_MODEL`, and `FLUENTDL_LLM_MATCH_FALLBACK_API_KEY`.

# 3. Common commands

All examples below use Fleetwood Mac's *Dreams* (`USWB11301111`), *Rumours*, and Spotify's official *This Is Fleetwood Mac* playlist.

### Search and cross-source matching

```bash
# Free-text search across multiple catalogs
fluentdl-cli search "Dreams Fleetwood Mac" --sources qobuz,tidal,deezer,youtube --limit 5

# Structured search by title and artist (and optional --album)
fluentdl-cli search --title "Dreams" --artist "Fleetwood Mac" --sources qobuz,tidal,deezer

# Match one track across every requested source (returns IDs, URLs, matchKind, and durationDeltaMs)
fluentdl-cli match --title "Dreams" --artist "Fleetwood Mac" --isrc USWB11301111 --sources qobuz,tidal,deezer,youtube

# Require exact ISRC matches only (no metadata fallback)
fluentdl-cli match --title "Dreams" --artist "Fleetwood Mac" --isrc USWB11301111 --strict-isrc
```

### Downloading tracks, albums, and playlists

```bash
# Download by track, album, or playlist URL
fluentdl-cli download "https://open.spotify.com/track/0ofHAoxe9vBkTCp2UQIavz" --out ~/Music
fluentdl-cli download "https://open.spotify.com/album/1bt6q2SruMsBtcerNVtpZB" --out ~/Music
fluentdl-cli download "https://open.spotify.com/playlist/37i9dQZF1DZ06evO00KN2M" --out ~/Music

# Preview what would match without writing any audio files
fluentdl-cli download "https://open.spotify.com/album/1bt6q2SruMsBtcerNVtpZB" --dry-run

# Download by title and artist, or directly by ISRC
fluentdl-cli download --title "Dreams" --artist "Fleetwood Mac" --out ~/Music
fluentdl-cli download --isrc USWB11301111 --out ~/Music

# Choose source fallback order, format, and YouTube fallback
fluentdl-cli download "https://open.spotify.com/track/0ofHAoxe9vBkTCp2UQIavz" \
  --sources qobuz,tidal,deezer,youtube --quality lossless --allow-lossy --out ~/Music

# Download a saved JSON batch file
fluentdl-cli download --input tracks.json --out ~/Music
```

Useful `download` flags:
- `--sources qobuz,tidal,deezer` sets fallback order (add `youtube` to fall back to YouTube audio).
- `--quality lossless|mp3` defaults to `lossless`; pass `--allow-lossy` to permit lossy fallback when a source lacks FLAC.
- `--strict-isrc` requires exact ISRC matches on supporting sources.
- `--dry-run` resolves matches and emits JSONL results without downloading files.
- `--tag-from-input` overrides embedded tags and filenames with metadata from the input URL or JSON.
- `--input tracks.json` reads a saved JSON batch file instead of stdin.

### Playlists and diagnostics

```bash
# List playlists owned by your signed-in accounts
fluentdl-cli playlists list --sources spotify,tidal,qobuz,deezer

# Export every track in a public or signed-in playlist as JSON
fluentdl-cli playlists tracks --url "https://open.spotify.com/playlist/37i9dQZF1DZ06evO00KN2M"

# Stream large playlists in chunks as JSONL
fluentdl-cli playlists tracks --url "https://open.spotify.com/playlist/37i9dQZF1DZ06evO00KN2M" --jsonl

# Inspect configured sources (booleans only) and update yt-dlp
fluentdl-cli check-settings
fluentdl-cli config show
fluentdl-cli update-ytdlp
```

# 4. Scripting and AI agents

`download`, `stream`, `match`, and `playlists tracks` accept JSON on stdin and emit compact JSON or JSON Lines (JSONL) on stdout for shell scripts, host apps, and AI coding agents.

### How to hook up an AI agent

1. Install `fluentdl-cli` on `PATH` and sign in once yourself (`fluentdl-cli auth login tidal|spotify` or `fluentdl-cli config set <key> --stdin`). Never paste tokens or passwords into an agent prompt.
2. Copy [`FluentDL.Cli/SKILL.md`](https://github.com/DerekYang2/FluentDL/blob/master/FluentDL.Cli/SKILL.md) into your agent's skills directory (for example `~/.config/opencode/skills/fluentdl-cli/SKILL.md` or `~/.claude/skills/fluentdl-cli/SKILL.md`), or point your agent at it in your instructions.
3. Ask the agent to verify setup with `fluentdl-cli check-settings` before running searches, matches, or downloads.

### Pros of using an agent with `fluentdl-cli`

- **Multi-step workflows from plain instructions:** An agent can read a playlist, compare matches across Qobuz, TIDAL, and Deezer, inspect `durationDeltaMs` and `matchKind`, and download only the tracks that meet your criteria.
- **Better handling of tricky misses:** When a track misses by ISRC (for example due to cross-script artist names or remaster subtitles), an agent can inspect `search` results, pick the right release, and retry with a specific catalog URL or ID.
- **Secret-safe inspection:** `check-settings`, `auth status`, and `config show` print booleans only, so the agent can diagnose missing logins without ever reading your ARLs, tokens, or API keys.
- **Composable batch automation:** Because stdout is machine-readable JSON and JSONL, agents can combine `fluentdl-cli` with local library tools, CSVs, or playlist diffs without brittle text scraping.

### Cons and tradeoffs

- **Less readable for direct human terminal use:** Output is strict JSON and JSONL, so running commands by hand often benefits from piping through `jq` (or using the FluentDL desktop UI for visual browsing).
- **Risk of unwanted downloads if left unchecked:** Without guardrails, an agent can fill disk space or pull a wrong version on loose matches. Instruct the agent to run `--dry-run` first or pass `--strict-isrc` for unattended runs.
- **Service rate limits:** Automated loops over large playlists can hit Qobuz, TIDAL, Deezer, or Spotify rate limits faster than interactive browsing.
- **Extra latency and model cost:** Routing simple one-off downloads through an LLM agent takes more time and tokens than running `fluentdl-cli download <url>` directly.
