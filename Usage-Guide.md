For Version: `3.8.0.0`

Sections marked *Next release* describe features that aren't in 3.8.0.0 yet.

# 1. Search

## 1.1 Search Bar
You may either search regular queries or paste a link to a specific playlist/song.
Upon the reaching the bottom of the results, more will be automatically loaded. 

### Regular Queries
Select the source to search from using the **Source** dropdown menu. This allows you to target specific platforms like Deezer, Qobuz, Spotify, or YouTube.

![Search Interface and Source Dropdown](https://github.com/user-attachments/assets/7fc96e7d-1dd2-496d-b135-b1fc9870f020)

### URL Support
If you cannot find a track with the built-in search, you can use URLs from online web players. All web players have options to copy song links. For example, in the [Qobuz web player](https://play.qobuz.com/), press the **three dots** beside a track and then **Share**.

![Sharing Links from Web Players](https://github.com/user-attachments/assets/72b51d19-4674-48fa-8479-149290950320)

Generally supported links:
- Individual track urls
- Album urls
- Playlist urls
- Qobuz only: label url and artist url (both store and web player)

If there are any other urls you would like added, open a Github issue.

### Universal Input
Links to albums, playlists, and single tracks can be entered directly in the search bar. The app will automatically parse the link even if the **Source** dropdown does not match the link's origin.

![Universal Link Results](https://github.com/user-attachments/assets/53e2ee89-f3e8-4222-9651-c7905ffcc225)

## 1.2 Advanced Search
Search with filters on artists, album, and song title. Not all fields are required; you may choose which filter(s) to apply. 

> **Note:** Search filters are officially supported for **Deezer** and **Spotify**. **Qobuz** has some support, while **YouTube** is entirely manually implemented and may have poor results.

<img width="765" height="100" alt="image" src="https://github.com/user-attachments/assets/504502e6-e9ab-43b6-a032-5203b5f7eafd" />


## 1.3 Preview (Sidebar)
<img align="right" src="https://github.com/user-attachments/assets/0691355b-7051-4bc9-b4a4-78bded07c801">

The buttons on the top are self-explanatory. Note that there is a **knob** on the edge of the sidebar which you can hold and drag to resize the preview pane.

* **Direct Download:** Download songs immediately from the Preview buttons.
* **Add to Queue:** Use this if you wish to convert the track to a different source or download multiple tracks later.


## 1.4 Album Objects
* **Album Mode:** This can be enabled via the search source dropdown. Currently, this mode only exists on the Search page.
* **Functionality:** Album mode causes searches to show full albums instead of single tracks. Selecting an album opens it in the preview sidebar. 
* **Batch Actions:** Adding an album to the queue automatically adds every track from that album.

<img width="1079" height="608" alt="Album Mode Results" src="https://github.com/user-attachments/assets/708dfcd1-bf17-437b-aaa3-bb4af3e21c17" />

### Features Unique to Albums
* **Metadata & Tracklists:** Clicking into an album displays its metadata and tracklist in the preview sidebar.
* **Track Previews:** Selecting a track within the sidebar tracklist will play a preview of that specific song.
* **Cover Art:** To download cover art, ensure **Album Subfolders** is enabled in:
  `Downloads > Subfolder Options > Album Subfolder Options`.

<img width="475" height="593" alt="Album Preview Details" src="https://github.com/user-attachments/assets/196af793-b8c1-42e5-9aec-ab52ad132748" />

---

# 2. Local Explorer
To get started, add audio files using **Add folder** or **Add files**. You may additionally use the **Add X to queue** button.

## 2.1 Metadata Editing
Click on a file in the list to open the Preview sidebar. The toolbar contains an **Edit** button:

<img width="393" height="62" alt="Edit Metadata Button" src="https://github.com/user-attachments/assets/c17f2df4-b455-47a7-b956-533fa558be90" />

This opens a menu to edit different fields and change the cover art. 

* **Cover Art:** Press **Add cover art** to browse for an image file.
* **Separators:** For field lists such as artists or genres, use a semicolon (`;`) as a separator.
* **Saving:** Remember to press **Save** to apply changes. 

> **Tip:** It is recommended to not have these tracks playing in another app while editing, as this could lock the files and prevent saving.

<img width="695" height="510" alt="Metadata Editing Menu" src="https://github.com/user-attachments/assets/e4741391-318b-4f70-b146-6743a2ce352e" />

## 2.2 Spectral Analysis
Press the **Analyze** button in the Preview toolbar. If the button is hidden, press the **three dots** or resize your window. This opens a popup showing a spectrogram generated through FFmpeg.

* **Zooming:** Hold **Ctrl** and scroll to zoom. Touchpad pinching and standard zoom gestures are supported.
* **Reset Zoom:** Returns to the full spectrogram.
* **Quality Verification:** Files can be upsampled, meaning bitrate may be inaccurate. Spectrograms help determine if a file is truly lossless. For more info, see [this guide on interpreting spectrograms](https://erikstechcorner.com/2020/09/how-to-check-if-your-flac-files-are-really-lossless/).

<img alt="Spectrogram View" src="https://github.com/user-attachments/assets/d698dbc5-144e-4d29-a1f0-bcf442d5bc82" />

## 2.3 Audio Format Conversions
Press the **Convert** button, select the output location, and adjust settings. Some formats support **VBR (Variable Bit Rate)**, which provides high audio quality with a smaller file size. 

> **Note:** This process creates a new file and does not remove the original.

<img width="987" height="811" alt="Conversion Interface" src="https://github.com/user-attachments/assets/dcbf160d-740d-4ff1-9f18-c14efd491fba" />

## 2.4 Lyrics

Press the **Lyrics** button to open this popup. This downloads lyric files for everything currently loaded in the Local Explorer page.

You may press the eye icon to preview what text was downloaded and the folder icon to open it in File Explorer.
<img width="731" height="614" alt="image" src="https://github.com/user-attachments/assets/424c9ee5-6b85-46cb-9f00-fa59dd4caba5" />


The settings used (unsynced, synced, file extension, etc.) can be configured in Settings page > Download Lyrics.
<img width="1336" height="320" alt="image" src="https://github.com/user-attachments/assets/230fe369-80c2-499a-87a1-f3b17e3ab132" />

Enable lyric downloading if you want these to be automatically downloaded alongside tracks. Most popular players, such as Foobar or Musicbee have built-in support for `.lrc` files.

## 2.5 ReplayGain

*Next release*

Press the **ReplayGain** button to open this popup. It measures the loudness of every track in the Local Explorer list and writes ReplayGain tags, so players can play them all at the same loudness. It only writes tags and never changes the audio.

Choose your options, press **Analyze** to see each track's loudness and gains, then press **Write tags** to save them. Hover over an option to see what it does. A warning icon marks any track that would clip.

<!-- Screenshot: the ReplayGain dialog after Analyze, with a few results and one warning icon -->

See [ReplayGain](https://github.com/DerekYang2/FluentDL/wiki/ReplayGain) for what each option does and how to set up your player.

---

# 3. Queue
Tracks are added to this page from the Search or Local Explorer sections.

## 3.1 Convert
The conversion menu allows for matching tracks between different streaming services (e.g., matching a Spotify playlist to Qobuz equivalents for high-res downloading).

**Example Workflow:**
1. **Spotify -> Qobuz**: Match high-quality versions.
2. **Spotify -> YouTube**: Cleanup any failures from the first step.
3. **Qobuz/YouTube -> Local**: Final download.

**Matching Logic:** FluentDL uses **ISRC matching** (unique identifiers) first. If an exact match is not found, it resorts to metadata matching (titles/artists), which may occasionally result in errors.

<img width="345" height="412" alt="Service Conversion" src="https://github.com/user-attachments/assets/a8793223-19d3-41ca-8236-9b10ebea2c40" />

## 3.2 Status Codes
After conversion, results are categorized by tabs. Status colors also appear as circles on the corner of the album art.

* **Success (Green):** Exact match found using ISRC.
* **Warning (Yellow):** Attempted match made using metadata.
* **Error (Red):** Both methods failed; no match found.

<img width="507" height="108" alt="Status Tabs" src="https://github.com/user-attachments/assets/5b93d79c-2e5a-4bd8-9528-a77909b43cb7" />

## 3.3 Downloading
There are two ways to download from the queue:
1. Set **Convert output** as `local`.
2. Use the **Download button** (converts all input sources to local files).

Once complete, the queue item is replaced by the local file, allowing for spectral analysis or previewing.

### Account Requirements

| Service | Download Quality & Authentication |
| :--- | :--- |
| **YouTube** | No Auth required (128 kbps OPUS) |
| **Deezer** | **Free:** 128 kbps MP3 / **Premium:** 320 kbps MP3 or 16-bit FLAC |
| **Qobuz** | **Free:** 30s preview / **Premium:** Up to 24-bit/192kHz FLAC |
| **Spotify** | Not directly available (Uses matching from other sources) |

## 3.4 Restore and Backup

You have the option to restore old queue states. This can also be used to import and export your queue state (new device, share with someone, etc.).

<img width="558" height="393" alt="image" src="https://github.com/user-attachments/assets/3695e9dd-f474-4b07-a72b-6d1a825852d1" />

From the dropdown, you can select an automatically created backup. This setting must be enabled and automatic backups are created everytime you clear the queue. FluentDL will only retain up to the last 10 backups (you can reduce the amount in settings).

You may additionally press `Browse`, where you can upload a user-created backup/restore point. This will load it into the dropdown options and select it.

To create a manual backup/restore point, press the `Export` button to save the current queue state.

## 3.5 Compact layout

*Next release*

Press **List** at the top left of the Queue page to switch to a compact layout that fits more tracks on screen. FluentDL remembers your choice between launches. The standard layout stays the default.

<!-- Screenshot: the Queue page in the compact layout, with a mix of local and online tracks -->

* **Columns:** Each row shows the title, artist, album, year, duration and source. Album, year and source hide as the window gets narrower. Long titles and artist names scroll.
* **Row button:** Each row has one button. It shows a progress ring while the track converts. For local files, it opens the spectrogram.
* **Row menu:** Right-click a row, or select it and press **Shift+F10**, for its other actions: copy the track link, download the cover, remove it from the queue, open a local file in File Explorer, and view the command output.

---

# 4. Settings

Before using the application, you should head over to settings to set authentication values and configure your preferences. You can open the page through the navigation menu (bottom-left).

## 4.1 Backup
If you need to uninstall and reinstall, or install on another machine, you can export your settings as a JSON file and reimport them:
<img alt="image" src="https://github.com/user-attachments/assets/e44c6829-7a9f-4c4f-8264-439641003bf8" />

## 4.2 FFmpeg
FluentDL comes with an FFmpeg exe that contains aac/opus support. You can bring your own FFmpeg, but if it does not include aac/opus support, YouTube downloads will likely fail. 

ARM users may need to bring their own FFmpeg executable through this setting.

- Press `Browse` to select the directory that *contains* the ffmpeg exe.
- `Reset to Built-In` will clear the directory and use the default FluentDL exe.

<img width="1133" height="113" alt="image" src="https://github.com/user-attachments/assets/e6e96737-7a91-456e-8d3e-0d526a0b2dc7" />

## 4.3 yt-dlp

The built-in YouTube libraries (YouTube Explode) can take a while to release fixes to downloading. yt-dlp is a larger library that is more actively maintained.

FluentDL does not have a bundled yt-dlp and you must download the `yt-dlp.exe` yourself from the [repo] (https://github.com/yt-dlp/yt-dlp#release-files).

Next, press `Browse` to add the exe path to FluentDL:
 
<img width="1135" height="234" alt="image" src="https://github.com/user-attachments/assets/f4951cd9-e969-4be3-b741-322bd77ab45b" />

From there you have a few options:
- Enable yt-dlp 
- Auto-update: will call the `yt-dlp.exe -U` for you automatically on FluentDL startup
- `Update`: Will run `yt-dlp.exe -U` with the executable you attached. The current exe version is always displayed beside this button.

## 4.4 Some Additional Notes

The settings themselves contain explanations and are pretty self-explanatory, but here are some potentially helpful notes:

### Authentication Settings

You can click on the `Logged In` to see more information. If not logged in, certain features may not work. For Deezer, you can still search/match, just not download. For Qobuz and Spotify, basically all features (searching, matching, downloading) won't work.

<img alt="image" src="https://github.com/user-attachments/assets/f8687830-7a67-43e6-ac9a-37f28101fa89" />

Upon clicking `Save`, the status of `Logged In` or not will update right away (no need to close and reopen app).

<img alt="image" src="https://github.com/user-attachments/assets/c7517a68-8359-4c12-9c67-3a6da2df2ad3" />

You may have to check this area once in a while if you notice something is wrong/broken. 
- Deezer ARLs expire after a while (few weeks or months)
- Qobuz does not expire assuming you provide the [app id/secret it is bound to](https://github.com/DerekYang2/FluentDL/wiki/Authentication#qobuz-app-id-and-app-secret)
- Spotify app id/secrets do not expire

## 4.5 Subfolder Settings
<img alt="image" src="https://github.com/user-attachments/assets/cebbf584-7f8b-4cb6-937c-142554b1eb74" />

There are two settings related to subfolder creation. These place your downloads in additional folders inside the selected download directory.

#### 1. Create Track Subfolder
* **What it does:** Places **every individual song** into a user-defined folder structure and creates the folders if they don't exist.
* **Note:** This applies to both single tracks and tracks within an album.

#### 2. Create Album Subfolder
* **What it does:** Creates one folder for an **entire album**.
* **The Priority Rule:** This setting **takes precedence** over Track Subfolder rules when you download a full album. It ensures all songs from the same download stay grouped together.

### Wildcards

Wildcards are variables that the app fills in using the song's metadata. In settings, you can hover over the wildcard buttons to understand what they mean.

<img width="857" height="148" alt="image" src="https://github.com/user-attachments/assets/1f0200ed-1cd2-4d6d-b19f-ec0c1425daa4" />

If you leave them blank, FluentDL will use default wildcard settings.

### Example Rules
Here are some example setups which might give you a clearer understanding of these settings.

#### Per-Track Organization
Track Subfolder: `Enabled`

Album Subfolder: `Disabled`

Track Subfolder Rule: `{artist}/{year} - {album}`

- **Example Result:** `Music Folder/Daft Punk/2001 - Discovery/1. One More Time.flac`
- In this setup, ALL downloads, regardless of album download or single download, will be organized the same way.

#### No Organization
Track Subfolder: `Disabled`

Album Subfolder: `Enabled`

Album Subfolder Rule: `{artist} - {album}`

- **Single Download Result:** `Downloads/1. One More Time.flac`
- **Album Download Result:** `Downloads/Daft Punk - Discovery/1. One More Time.flac`
- This setup treats FluentDL more like a downloader tool that just directly hands you the downloads you asked for.

## 4.6 ReplayGain

*Next release*

**Settings > Downloads > ReplayGain** can write ReplayGain tags to your downloads, so players can play every track at the same loudness. All of these are off or 0 by default:

<!-- Screenshot: Settings > Downloads > ReplayGain, expanded -->

* **Tag Downloads:** Writes track gain to every track after it downloads.
* **Album Gain for Album Downloads:** Also writes album gain when you download a whole album from Search. Albums added to the queue get track gain only.
* **Gain Adjustment:** Adds the same number of dB to every gain. Many people use -5 dB.
* **Prevent Clipping:** Lowers positive gains that would push a track past full scale.

The gain adjustment and clipping settings are also the starting values for the ReplayGain popup in Local Explorer. Changes in the popup apply to that run only. See [ReplayGain](https://github.com/DerekYang2/FluentDL/wiki/ReplayGain) for details on each setting.

## 4.7 Diagnostics

*Next release*

**Settings > Diagnostics > Application logs** has an **Open folder** button for FluentDL's log files, and a **Verbose logging** switch that adds extra detail while you reproduce a problem. Attach a log when you report a bug. See [Logging and diagnostics](https://github.com/DerekYang2/FluentDL/wiki/Logging-and-diagnostics) for what the logs contain and where they're stored.


