For version `4.0.0.0`.

## Table of contents

<table>
<tr>
<td valign="top">

**[1. Search](#1-search)**
- [1.1 Search bar](#11-search-bar)
- [1.2 Advanced search](#12-advanced-search)
- [1.3 Preview sidebar](#13-preview-sidebar)
- [1.4 Albums](#14-albums)

**[2. Local](#2-local)**
- [2.1 Edit metadata](#21-edit-metadata)
- [2.2 Spectrogram](#22-spectrogram)
- [2.3 Convert audio formats](#23-convert-audio-formats)
- [2.4 Lyrics](#24-lyrics)
- [2.5 ReplayGain](#25-replaygain)

</td>
<td valign="top">

**[3. Queue](#3-queue)**
- [3.1 Convert](#31-convert)
- [3.2 Results](#32-results)
- [3.3 Albums in the Queue](#33-albums-in-the-queue)
- [3.4 Download](#34-download)
- [3.5 Upload a playlist](#35-upload-a-playlist)
- [3.6 Restore and backup](#36-restore-and-backup)
- [3.7 Compact layout](#37-compact-layout)

</td>
<td valign="top">

**[4. Settings](#4-settings)**
- [4.1 Service Access](#41-service-access)
- [4.2 Updates](#42-updates)
- [4.3 Backup settings](#43-backup-settings)
- [4.4 FFmpeg](#44-ffmpeg)
- [4.5 yt-dlp](#45-yt-dlp)
- [4.6 Subfolders](#46-subfolders)
- [4.7 ReplayGain](#47-replaygain)
- [4.8 Diagnostics](#48-diagnostics)

</td>
</tr>
</table>

# 1. Search

## 1.1 Search bar

Type a query, or paste a link to a track, album or playlist. More results load as you scroll to the bottom.

### Sources

Pick the service to search in the **Source** dropdown: Deezer, Qobuz, Spotify, TIDAL or YouTube.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/search-source.png" alt="Source dropdown with Album mode" width="375" />

### Links

If search can't find a track, paste its link from the service's web player or app. Every service has a **Share** or **Copy link** option. In the [Qobuz web player](https://play.qobuz.com/), for example, press the **three dots** beside a track, then **Share**.

![Sharing Links from Web Players](https://github.com/user-attachments/assets/72b51d19-4674-48fa-8479-149290950320)

| Link type | Supported on |
| --- | --- |
| Track | All services |
| Album | All services |
| Playlist | All services. Private playlists need you to sign in to that service. |
| Artist and label | Qobuz only, from the store or the web player |

FluentDL recognizes the link's service by itself, so the **Source** dropdown doesn't need to match. Tracks from playlist links appear as each page loads. If a page fails, FluentDL keeps the tracks it already loaded and says the results are incomplete.

![Universal Link Results](https://github.com/user-attachments/assets/53e2ee89-f3e8-4222-9651-c7905ffcc225)

To request another link type, open a [GitHub issue](https://github.com/DerekYang2/FluentDL/issues).

## 1.2 Advanced search

Search by artist, album and title. Fill in any combination of the fields.

> [!NOTE]
> How well the filters work depends on the service. Deezer and Spotify give the best results, and YouTube the weakest.

<img width="765" height="100" alt="Advanced search fields" src="https://github.com/user-attachments/assets/504502e6-e9ab-43b6-a032-5203b5f7eafd" />

## 1.3 Preview sidebar

<img align="right" src="https://github.com/user-attachments/assets/0691355b-7051-4bc9-b4a4-78bded07c801">

Select a result to open it in the sidebar, where you can listen to it, see its metadata and available quality, and use its toolbar:

- **Download** saves it right away.
- **Add to Queue** keeps it for converting to another service or downloading later.

Drag the handle on the sidebar's edge to resize it. The preview volume is shared with the Queue and Local pages.

<br clear="right">

## 1.4 Albums

Turn on **Album mode** in the **Source** dropdown to get albums instead of tracks.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/search-album.png" alt="Album search results with an album open in the sidebar" />

- Select an album to see its metadata and track list in the sidebar. Select a track in the list to play it.
- **Add to Queue** adds the album as one row. See [Albums in the Queue](#33-albums-in-the-queue).
- To save the album's cover as `cover.jpg`, turn on **Download Cover Art Image** under Settings > Downloads. FluentDL puts it in the album's subfolder.


---

# 2. Local

Local works with audio files on your PC. Press **Add folder** to scan a folder and its subfolders, or **Add files** to pick files. **Add to queue** sends the loaded files to the Queue.

Press **List** for a compact layout. FluentDL remembers your choice.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/local.png" alt="Local with a track open in the sidebar" />

## 2.1 Edit metadata

Select a file, then press **Edit** in the sidebar toolbar.

<img width="393" height="62" alt="Edit Metadata Button" src="https://github.com/user-attachments/assets/c17f2df4-b455-47a7-b956-533fa558be90" />

- Press **Add cover art** to choose an image file.
- Separate multiple artists or genres with a semicolon (`;`).
- Press **Save** to write the changes.

> [!TIP]
> Close the file in other players first. A player that has the file open can stop FluentDL from saving.

<img width="695" height="510" alt="Metadata Editing Menu" src="https://github.com/user-attachments/assets/e4741391-318b-4f70-b146-6743a2ce352e" />

## 2.2 Spectrogram

Press **Analyze** in the sidebar toolbar. If you can't see it, press the **three dots** or widen the window.

The spectrogram uses [spek-z](https://github.com/DerekYang2/spek-z) and draws while it analyzes. It shows whether a file is really lossless. A FLAC made from an MP3, for example, has no content above the MP3's cutoff. For more, see [this guide on reading spectrograms](https://erikstechcorner.com/2020/09/how-to-check-if-your-flac-files-are-really-lossless/).

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/spectrogram.png" alt="Spectrogram of a FLAC file with the spectrum profile turned on" />

| Action | How |
| --- | --- |
| Zoom around the pointer | Ctrl+scroll, a touchpad pinch, or `+` and `-` |
| Reset the zoom | **Reset zoom**, or `R` |
| Read a point's time, frequency and level | Hover over the plot, or move with the arrow keys |
| Select a passage | Drag across the plot, or Shift+Left or Right |
| Clear the selection | **Clear selection**, or Esc |
| Change the palette, window function, FFT size, channel or stream | The toolbar buttons, or `P`, `F`, `W`, `C` and `S` (add Shift to go backwards) |
| Set the dB range | **dB limits** |
| Save as PNG | **Save image** |

Two options help with checking quality:

- **Spectrum profile** draws the average level at each frequency, for the whole track or the selected passage.
- **Cutoff marker** marks the frequency where the audio stops. **Reference lines** can add the cutoffs of common MP3 encoder settings for comparison.

The same song converted to 128 kbps AAC. The cutoff marker finds the drop at about 15.8 kHz, where the FLAC above has content up to 22 kHz:

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/spectrogram-cutoff.png" alt="Spectrogram of a 128 kbps AAC file with the cutoff marker at 15.8 kHz" />

## 2.3 Convert audio formats

Press **Convert**, choose an output folder and format, then press **Convert**. FluentDL writes new files and keeps the originals.

| Formats | Options |
| --- | --- |
| FLAC, ALAC | Lossless |
| MP3, AAC, Vorbis, Opus | A fixed bitrate, or VBR where the format supports it. AAC goes up to 320 kbps. |

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/local-convert.png" alt="Convert Audio Format dialog after converting six tracks to AAC" width="486" />

> [!NOTE]
> Tracker modules (`.xm`, `.it`, `.mod`, `.s3m`) and game music formats (`.spc`, `.vgm` and similar) can't be converted.

## 2.4 Lyrics

Press **Lyrics** to download lyrics for every file in Local. Press the eye icon to preview a result, or the folder icon to open it in File Explorer.

<img width="731" height="614" alt="Lyrics dialog" src="https://github.com/user-attachments/assets/424c9ee5-6b85-46cb-9f00-fa59dd4caba5" />

Choose synced or unsynced lyrics and the file extension under Settings > Downloads > **Download Lyrics**. Turn on **Enable Lyrics Download** to get lyrics with every download. Players such as foobar2000 and MusicBee read `.lrc` files.

<img width="1336" height="320" alt="Lyrics settings" src="https://github.com/user-attachments/assets/230fe369-80c2-499a-87a1-f3b17e3ab132" />

## 2.5 ReplayGain

Press **ReplayGain** to measure every file in Local and write ReplayGain tags, so players play them at the same loudness. Press **Analyze**, check the results, then press **Write tags**.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/replaygain-dialog.png" alt="ReplayGain dialog after Analyze" width="607" />

See [ReplayGain](https://github.com/DerekYang2/FluentDL/wiki/ReplayGain) for details.

---

# 3. Queue

Add tracks and albums from Search or Local.

| Button | What it does |
| --- | --- |
| **Convert** | Matches every row on another service. See [Convert](#31-convert). |
| **Download** | Downloads every row. See [Download](#34-download). |
| **Upload** | Saves the queue's tracks as a playlist. See [Upload a playlist](#35-upload-a-playlist). |
| **Restore** | Loads or saves a backup of the queue. See [Restore and backup](#36-restore-and-backup). |
| **Clear** | Empties the queue. |
| **List** | Switches to the compact layout. |

Long downloads and conversions show an estimate of the time remaining.

## 3.1 Convert

**Convert** finds each row's track on another service, for example a Spotify playlist on Qobuz.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/queue-convert.png" alt="Convert Sources dialog converting Deezer to TIDAL" width="254" />

An example workflow:

1. Convert Spotify to Qobuz to get high-quality versions.
2. Convert the failures to YouTube.
3. Download the queue.

### How matching works

1. **ISRC.** FluentDL looks up the track's ISRC, a code that identifies one recording, on the target service.
2. **Through Spotify.** A track without an ISRC, such as a local file or a YouTube video, is searched on Spotify by artist and title. If Spotify's top result is within 2 seconds of the track's length, FluentDL uses that result's ISRC.
3. **Metadata.** Otherwise FluentDL compares titles, artists and lengths. Names written in Cyrillic match their Latin spelling.

## 3.2 Results

After converting, the Conversion Summary sorts the results into tabs. Each row's cover also shows a colored dot.

| Color | Meaning |
| --- | --- |
| Green | Exact match, by ISRC |
| Yellow | Likely match, found through Spotify or by metadata. Check these. |
| Red | No match found |

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/queue-summary.png" alt="Conversion Summary with two exact matches" width="411" />

## 3.3 Albums in the Queue

An album from Search is one row in the Queue.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/queue-album.png" alt="Queue with a track and an album row" width="780" />

- Press the expand button on the row, or choose **Expand album into tracks** from its menu, to replace it with its tracks in album order.
- Downloading an album also replaces it with its tracks. Tracks that fail stay in the Queue so you can retry them.
- Converting an album finds the same album on the target service, by UPC where possible.

<table>
<tr>
<td valign="top"><img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/queue-expand-confirm.png" alt="Expand album into tracks confirmation" width="402" /></td>
<td valign="top"><img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/queue-expanded.png" alt="Queue after expanding the album into 13 tracks" width="390" /></td>
</tr>
</table>

## 3.4 Download

Press **Download**, or convert with **Local** as the output. Each finished row becomes the downloaded file, so you can preview it or open its spectrogram.

The quality you get depends on the service, your account and Settings > Downloads > **Download Quality**. Settings > Authentication > **Service Access** shows what your accounts allow.

| Service | Without an account | With an account |
| --- | --- | --- |
| YouTube | 128 kbps Opus | Not needed |
| Deezer | Can't download | Free: 128 kbps MP3. Premium: 320 kbps MP3 or 16-bit FLAC. |
| Qobuz | Can't download | Free: 30-second samples. Subscription: up to 24-bit/192 kHz FLAC. |
| TIDAL | Can't download | Subscription or trial: up to 24-bit/192 kHz FLAC |
| Spotify | Convert to another service first | Convert to another service first |

## 3.5 Upload a playlist

Press **Upload** to save the queue's tracks as a playlist on Deezer, Qobuz, Spotify or TIDAL.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/queue-upload.png" alt="Upload playlist dialog for TIDAL" width="369" />

1. Choose the service. Only the queue's tracks from that service are uploaded, so convert the queue to it first.
2. Choose **Create a new playlist** and enter a name, a description and a visibility, or choose one of your playlists to add to.
3. Check the summary. It shows how many tracks will be saved. Album rows and duplicates, including tracks already in the playlist, are left out.
4. Press **Upload** or **Add to playlist**. When it finishes, press **Open playlist** to see it.

You need to sign in to the service first. See [Authentication](https://github.com/DerekYang2/FluentDL/wiki/Authentication). Spotify only lets FluentDL choose whether a playlist shows on your profile. Change its privacy in Spotify.

## 3.6 Restore and backup

Press **Restore** to load an earlier queue, or to move a queue to another PC.

<img width="558" height="393" alt="Restore dialog" src="https://github.com/user-attachments/assets/3695e9dd-f474-4b07-a72b-6d1a825852d1" />

- **Automatic backups:** when they're turned on in Settings, FluentDL saves a backup each time you clear the queue. It keeps the last 10, or fewer if you set a lower number. Pick one from the dropdown.
- **Export** saves the current queue to a file.
- **Browse** loads a file you exported.

## 3.7 Compact layout

Press **List** for a compact layout. FluentDL remembers your choice.

- Rows show the title, artist, album, year, length and source. Album, year and source hide in narrow windows.
- The button on each row shows progress, or opens the spectrogram for downloaded files.
- Right-click a row, or press **Shift+F10**, for its other actions.

---

# 4. Settings

Open **Settings** from the bottom of the navigation menu. Most settings explain themselves. This section covers the ones that need more detail.

| Section | Contains |
| --- | --- |
| General | Playback, notifications, conversion threads, queue backups, FFmpeg and yt-dlp |
| Downloads | Folder, file naming, subfolders, quality, lyrics and ReplayGain |
| Authentication | Service Access and each service's sign-in |
| Personalization | Theme and shortcut buttons |
| Import and Export | Saving and loading your settings, and resetting them |
| Diagnostics | Logs |
| About | Version and updates |

## 4.1 Service Access

Settings > Authentication > **Service Access** shows what works with the accounts you've added: search, playlist links, downloads and playlist upload, for each service. To sign in, see [Authentication](https://github.com/DerekYang2/FluentDL/wiki/Authentication).

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/settings-service-access.png" alt="Service Access table with a tooltip on a Limited cell" width="720" />

| Label | Meaning |
| --- | --- |
| **Ready** (green) | Works with your current setup. |
| **Limited** (yellow) | Partly works. For example, without a sign-in, playlist links load public playlists only. |
| **Unavailable** (red) | Needs a sign-in or a subscription you haven't added. |
| **Not checked** | FluentDL couldn't check yet, for example a saved TIDAL account whose subscription couldn't be verified. |
| **—** | Doesn't apply. For example, Spotify has no direct downloads. |

Hover over any cell to see why it has that label and what to do about it. In the screenshot above, the tooltip explains that Deezer playlist links are limited to public playlists until you sign in with your ARL.

Check here when something stops working. Sign-ins can expire:

- Deezer ARLs expire after a few weeks or months.
- Qobuz tokens keep working if you also save the [app ID and secret](https://github.com/DerekYang2/FluentDL/wiki/Authentication#qobuz-app-id-and-app-secret) they belong to.
- Spotify developer app credentials don't expire.

## 4.2 Updates

Settings > About > **App updates** checks for, downloads and installs new versions.

- **Microsoft Store installs** update from the Store.
- **Sideloaded installs** update from GitHub Releases. Installing needs administrator permission.

FluentDL waits for downloads, conversions, playlist uploads and file writes to finish before it installs. **Update Notifications** tells you when a new version is out.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/settings-app-updates.png" alt="Settings > About with App updates" width="785" />

## 4.3 Backup settings

To move FluentDL to another PC, or reinstall it, use Settings > Import and Export > **Import or Export Settings** to save your settings as a JSON file and load them again.

<img alt="Settings backup" src="https://github.com/user-attachments/assets/e44c6829-7a9f-4c4f-8264-439641003bf8" />

## 4.4 FFmpeg

FluentDL includes an audio-only FFmpeg for x64 and ARM64, with AAC (FDK), MP3, Opus and Vorbis encoders. You can use your own FFmpeg instead, but YouTube downloads may fail if it lacks AAC or Opus.

- **Browse** chooses the folder that *contains* `ffmpeg.exe`.
- **Reset to Built-In** goes back to the included FFmpeg.

To check that FluentDL can run your FFmpeg, open the [log](https://github.com/DerekYang2/FluentDL/wiki/Logging-and-diagnostics) after starting FluentDL or choosing a folder. `FFmpeg ready` shows the version it found, and `FFmpeg unavailable` gives the reason.

<img width="1133" height="113" alt="FFmpeg setting" src="https://github.com/user-attachments/assets/e6e96737-7a91-456e-8d3e-0d526a0b2dc7" />

## 4.5 yt-dlp

FluentDL's built-in YouTube library, YoutubeExplode, can take a while to fix download problems. [yt-dlp](https://github.com/yt-dlp/yt-dlp) updates more often. FluentDL doesn't include it.

1. Download `yt-dlp.exe` from the [yt-dlp releases](https://github.com/yt-dlp/yt-dlp#release-files).
2. Press **Browse** and choose it.
3. Turn on yt-dlp.

<img width="1135" height="234" alt="yt-dlp setting" src="https://github.com/user-attachments/assets/f4951cd9-e969-4be3-b741-322bd77ab45b" />

**Auto-update** runs `yt-dlp.exe -U` when FluentDL starts. **Update** runs it now. The installed version shows beside the button.

## 4.6 Subfolders

<img alt="Subfolder settings" src="https://github.com/user-attachments/assets/cebbf584-7f8b-4cb6-937c-142554b1eb74" />

Two settings put downloads into folders inside your download folder:

| Setting | What it does |
| --- | --- |
| **Create Track Subfolder** | Puts every track, single or from an album, into a folder built from your rule. |
| **Create Album Subfolder** | Puts all tracks of an album download into one folder. When you download a whole album, this overrides the track rule, so the album stays together. |

### Wildcards

Rules use wildcards that FluentDL fills in from each track's metadata. Hover over a wildcard button in Settings to see what it means. An empty rule uses the default.

<img width="857" height="148" alt="Wildcard buttons" src="https://github.com/user-attachments/assets/1f0200ed-1cd2-4d6d-b19f-ec0c1425daa4" />

### Examples

**Organize every track the same way**

| Setting | Value |
| --- | --- |
| Track subfolder | On, `{artist}/{year} - {album}` |
| Album subfolder | Off |

Result: `Music/Daft Punk/2001 - Discovery/1. One More Time.flac`, for single tracks and albums alike.

**Keep downloads flat, with albums grouped**

| Setting | Value |
| --- | --- |
| Track subfolder | Off |
| Album subfolder | On, `{artist} - {album}` |

Results: a single track goes to `Downloads/1. One More Time.flac`, and an album to `Downloads/Daft Punk - Discovery/1. One More Time.flac`.

## 4.7 ReplayGain

Settings > Downloads > **ReplayGain** can tag downloads with ReplayGain. It's off by default. Its gain adjustment and clipping settings are also the starting values in Local's ReplayGain dialog.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/settings-replaygain.png" alt="Settings > Downloads > ReplayGain" width="774" />
 See [ReplayGain](https://github.com/DerekYang2/FluentDL/wiki/ReplayGain).

## 4.8 Diagnostics

Settings > **Diagnostics** opens the log folder and turns verbose logging on or off. Attach a log when you report a bug. See [Logging and diagnostics](https://github.com/DerekYang2/FluentDL/wiki/Logging-and-diagnostics).
