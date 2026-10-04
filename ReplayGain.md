ReplayGain makes tracks play at the same loudness. FluentDL measures how loud each track is and writes the result to the file's tags. It never changes the audio itself. A player that supports ReplayGain reads the tags and turns each track up or down while it plays.

> ReplayGain isn't in FluentDL 3.8.0.0. It's coming in the next release.

FluentDL has ReplayGain in two places:

- The **ReplayGain** button in Local Explorer measures the tracks in the list and writes their tags.
- **Settings > Downloads > ReplayGain** can tag every download, and sets the starting values for the Local Explorer dialog.

## How FluentDL measures loudness

FluentDL follows ReplayGain 2.0. It decodes each track with the bundled FFmpeg and measures its loudness with the ITU-R BS.1770 method, which is also what rsgain, foobar2000 and MusicBee use. The gain is the change that brings a track to -18 LUFS. A track measured at -12.3 LUFS gets a gain of -5.70 dB.

We compared FluentDL with rsgain and MusicBee on the same files, and the gains matched within 0.03 dB.

## Track gain and album gain

Track gain makes every song play at the same loudness. Album gain keeps the loudness differences between songs on the same album.

Here is part of *A Feather on the Breath of God* by Gothic Voices and Emma Kirkby, at a gain adjustment of 0 dB:

| Track | Loudness | Track gain | Album gain |
| --- | --- | --- | --- |
| 1. Columba aspexit | -22.8 LUFS | +4.81 dB | +5.89 dB |
| 2. Ave generosa | -29.5 LUFS | +11.48 dB | +5.89 dB |
| 8. O Ecclesia | -21.7 LUFS | +3.69 dB | +5.89 dB |

- With **track gain**, Ave generosa is raised by 11.48 dB and plays as loud as everything else. Use this for shuffle and playlists that mix albums.
- With **album gain**, every track on the album is raised by the same 5.89 dB. Ave generosa stays about 8 dB quieter than O Ecclesia, the way the album was recorded. Use this when you listen to whole albums in order.

FluentDL can write both. Writing a tag and using it are separate settings, and your player decides which gain it uses:

- MusicBee: **Controls > Replay Gain** has Off, Smart Gain, Track Gain Only and Album Gain Only. Smart Gain is the default and lets MusicBee choose.
- foobar2000: the ReplayGain section of **Preferences > Playback** has a source mode of track, album, or by playback order.

If you want every track at the same loudness, set your player to track gain only. Album gain tags in your files then have no effect.

## Gain adjustment

Gain adjustment adds the same number of dB to every gain FluentDL calculates. It can be set from -9 dB to +6 dB.

- **0 dB** gives the standard -18 LUFS.
- **A negative value**, such as -5 dB, makes everything quieter. This leaves headroom, so quiet tracks can be raised without clipping. A 5 dB reduction is a common choice.
- **A positive value** makes everything louder, and makes clipping more likely.

The adjustment is saved in the tags, so other players see the adjusted gain too. MusicBee's "adjust calculated replaygain values" slider works the same way.

Use one gain adjustment for your whole library. Tracks tagged with different adjustments won't match each other.

## Clipping

Audio can't go above full scale (0 dBFS). If a player raises a track by a positive gain, the loudest moments can go over that limit and get cut off, which sounds like distortion. Only quiet tracks with loud peaks have this problem.

Ave generosa's loudest sample is at -8.5 dBFS:

| Gain adjustment | Track gain | Loudest point after gain | Result |
| --- | --- | --- | --- |
| 0 dB | +11.48 dB | +2.95 dBFS | Clips |
| 0 dB, with Prevent Clipping | +8.53 dB | 0 dBFS | No clipping, but about 3 dB quieter than the target |
| -5 dB | +6.48 dB | -2.05 dBFS | No clipping |

There are three ways to avoid clipping:

1. Let the player handle it. FluentDL writes each track's peak next to its gain, and players such as foobar2000 can use the peak to prevent clipping during playback.
2. Turn on **Prevent Clipping** in Settings, or **Lower gains that would clip** in the Local Explorer dialog. This lowers a positive gain just enough to keep the loudest point at 0 dBFS. It never lowers a gain below 0 dB and doesn't change negative gains. The track then plays quieter than the rest, in every player.
3. Use a negative gain adjustment.

Prevent Clipping is off by default, which matches MusicBee. Either way, the Local Explorer dialog shows a warning icon on every track that would clip.

MP3 and Opus files can decode to values above full scale. FluentDL reports these real peaks, so it can warn about clipping on a loud lossy file that another tool reports as peaking at exactly 1.0.

## Using the Local Explorer dialog

<!-- Screenshot: the ReplayGain dialog after Analyze, with a few results and one warning icon -->

1. Add tracks to Local Explorer with **Add folder** or **Add files**.
2. Select **ReplayGain** in the toolbar. The dialog works on every track in the list.
3. Choose your options. Hover over a checkbox to see what it does.
   - **Write track gain** and **Write album gain** choose which tags to write. Both are checked by default.
   - **Treat all tracks as one album** gives every track in the list the same album gain. Otherwise tracks are grouped by their album and album artist tags. Tracks with no album artist are also grouped by folder, and tracks with no album tag are grouped by folder only.
   - **Lower gains that would clip** is described under [Clipping](#clipping).
   - **Gain adjustment** starts at the value from Settings.
4. Select **Analyze**. The results list each track's loudness, track gain and album gain. A warning icon marks tracks that would clip, had their gain lowered, or couldn't be read. Hover over the icon for details.
5. Select **Write tags** to save the values. Nothing is written before this step.

Changing an option after analyzing clears the results, so you can't write gains calculated with the old options. **Cancel** stops an analysis, and **Close** closes the dialog. FluentDL stops the preview player before writing, because a playing file can't be saved.

The dialog's options apply to that run only. They don't change Settings.

## Tagging downloads

<!-- Screenshot: Settings > Downloads > ReplayGain, expanded -->

| Setting | Default | What it does |
| --- | --- | --- |
| Tag Downloads | Off | Writes track gain to every track after it downloads. |
| Album Gain for Album Downloads | Off | Also writes album gain when you download a whole album from Search. Greyed out while Tag Downloads is off. |
| Gain Adjustment | 0 dB | Used for downloads, and as the starting value in the Local Explorer dialog. |
| Prevent Clipping | Off | Used for downloads, and as the starting value in the Local Explorer dialog. |

Downloads get track gain only, with one exception. When Album Gain for Album Downloads is on, an album downloaded with the Search page's download button gets album gain too. FluentDL waits until every track has finished, then writes one album gain to all of them. If any track fails to download, the others get track gain only, because an album gain from part of an album would be wrong.

Albums added to the queue get track gain only. The queue holds single tracks, so it can't tell when an album is complete.

If tagging fails, the download still counts as successful and the error goes to the [log](https://github.com/DerekYang2/FluentDL/wiki/Logging-and-diagnostics).

## Tags FluentDL writes

| Format | Where the tags go |
| --- | --- |
| FLAC | Vorbis comments |
| MP3 | ID3v2 `TXXX` frames |
| M4A | iTunes metadata, as `----:com.apple.iTunes:REPLAYGAIN_TRACK_GAIN` and so on |
| Opus and Ogg Vorbis | Vorbis comments |

The tag names are `REPLAYGAIN_TRACK_GAIN`, `REPLAYGAIN_TRACK_PEAK`, `REPLAYGAIN_ALBUM_GAIN` and `REPLAYGAIN_ALBUM_PEAK`. Gains are written as `-5.70 dB` and peaks as `0.988312`, which is the format in the [ReplayGain specification](https://wiki.hydrogenaudio.org/index.php?title=Original_ReplayGain_specification#Metadata_format). Some tools add a `+` to positive gains, such as `+6.49 dB`. Players read both forms.

FluentDL only replaces the ReplayGain tags it writes. It leaves other loudness data alone, such as Opus `R128_*` tags, the Opus header gain, and Apple's `iTunNORM`.

Upper-case tag names work in the most players. VLC, for example, usually reads only upper-case names. MusicBee writes lower-case names in FLAC files, and most players accept either.

Apple Music and iTunes don't read ReplayGain tags. They use their own Sound Check data, which FluentDL doesn't write.

## Troubleshooting

**Everything is quieter with ReplayGain on.** That's expected. -18 LUFS is quieter than most modern releases, which are often mastered around -8 to -10 LUFS. Turn up your player's volume, or use a higher gain adjustment.

**A few tracks are louder or quieter than the rest.** They may have tags from another tool, or from a different gain adjustment. Run ReplayGain on them again with the same settings as the rest of your library.

**Tracks from one album got different album gains.** Their album or album artist tags probably differ. Fix the tags, or check **Treat all tracks as one album** when you run those tracks.

**A track says it couldn't be written.** Close any app that has the file open, and check that the file isn't read-only.
