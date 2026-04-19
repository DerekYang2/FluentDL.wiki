# Search 
### Search Bar
You may either search regular queries, or put a link to the playlist/song.

For regular queries, you may select the source to search from.

![image](https://github.com/user-attachments/assets/04bd870c-528c-417b-97c0-b773e5497df2)

If you cannot find the track with the built-in search, you can resort to URLs from online. All web players have options to copy song links. For example, in the [Qobuz web player](https://play.qobuz.com/), press the three dots beside a track and then `Share`:

![image](https://github.com/user-attachments/assets/72b51d19-4674-48fa-8479-149290950320)


Links of albums, playlists, and single tracks can be directly entered in the search bar (even if the source dropdown does not match).

![image](https://github.com/user-attachments/assets/53e2ee89-f3e8-4222-9651-c7905ffcc225)

### Advanced Search
Search with filters on artists, album, and song title. Not all fields are required, you may choose which filter(s) to apply. Search filters are officially supported for Deezer and Spotify. Qobuz and YouTube are manually implemented and may have worse results. 

<img width="119" height="46" alt="image" src="https://github.com/user-attachments/assets/dd0d0f9e-a311-4131-a4ff-7ef88f9cb1e3" />

### Preview (Sidebar)
The buttons on the top are self-explanatory. Note, there is a knob on the edge which you can hold and drag to resize the preview:

![image](https://github.com/user-attachments/assets/826457c2-a080-4bbc-a8c4-8fd3a19a0ced)

You may directly download songs from the Preview buttons, or press `Add to Queue` if you wish to convert it to a different source or download multiple tracks. 

### Album Objects
- Album objects, can be enabled via the search source dropdown `Album Mode` and only exist in the Search page for now. 
- Album mode causes searches to show albums instead of single tracks. You may then select to open them in preview sidebar, similar to tracks. From there, you can download the album or add to queue. Adding an album to queue adds all the album tracks to queue.
<img width="704" height="406" alt="image" src="https://github.com/user-attachments/assets/3455834b-eeb9-4b73-b2d3-80ae732748e4" />


### Differences with Album Objects
- Clicking into an album will show its metadata and tracklist in the preview sidebar.
- Selecting a track in the preview sidebar tracklist will play the song preview.
- Downloading albums and cover art is supported. Covert art downloading only happens if Album Subfolders is enabled (`Downloads > Subfolder Options > Album Subfolder Options`).
<img width="475" height="593" alt="image" src="https://github.com/user-attachments/assets/196af793-b8c1-42e5-9aec-ab52ad132748" />

# Local Explorer
To get started, add audio files using `Add folder` or `Add files`. You may additional use the `Add X to queue` button.

### Metadata Editing
Click on a file in the list to open the Preview sidebar. The toolbar should have an `Edit` button:

<img width="393" height="62" alt="image" src="https://github.com/user-attachments/assets/c17f2df4-b455-47a7-b956-533fa558be90" />

This opens a menu to edit different fields and even change the cover art. 

Press `Add cover art` to browse for an image file, otherwise the image will not be changed.

For field lists such as artist or genres, `;` is typically used to seperate fields.

Example below:

<img width="695" height="510" alt="image" src="https://github.com/user-attachments/assets/e4741391-318b-4f70-b146-6743a2ce352e" />

Finally, remember to press save to apply the changes. It will automatically reload the updated file in local explorer page. It is recommended to not have these tracks playing in an app, which could lock the files.

### Spectral Analysis
Press the `Analyze` button in the Preview toolbar. If the Analyze button is hidden, you may need to press the 3 dots to see more or resize your window.

This will open a popup that shows the spectrogram (generated through FFmpeg).

<img alt="image" src="https://github.com/user-attachments/assets/d698dbc5-144e-4d29-a1f0-bcf442d5bc82" />

You may zoom into different areas by holding Ctrl and scrolling. On touchpads, pinching and typical zoom gestures are supported.

Files can be upsampled, meaning that the listed bitrate may be inaccurate. Spectrograms help determine if a file is truly lossless and the approximate quality if it isn't. [Here is a blog](https://erikstechcorner.com/2020/09/how-to-check-if-your-flac-files-are-really-lossless/) that explains how to interpret spectrograms. 

### Audio Format Conversions
Press the `Convert` button, select the output location and settings, and watch the progress live. Some formats support VBR (variable bit rate), which can provide similar audio quality for less size. You can use the spectrogram viewer after to analyze how different bitrates/formats affect quality.

This does not remove the old files.

<img width="987" height="811" alt="image" src="https://github.com/user-attachments/assets/dcbf160d-740d-4ff1-9f18-c14efd491fba" />

# Queue
Tracks are added from the Search or Local Explorer page.

### Convert
The conversion menu is for matching between different streaming services. For example, if you want to download a playlist of Spotify tracks, but currently only have Qobuz credentials, you can convert them to Qobuz equivalents, then download.

You may select multiple inputs and only one output. All the input types will be converted to the output source. Example (convert Qobuz/Spotify tracks in Queue to Deezer equivalents):
 
<img width="345" height="412" alt="image" src="https://github.com/user-attachments/assets/a8793223-19d3-41ca-8236-9b10ebea2c40" />

Example workflow to download spotify playlists (and you have Qobuz premium):
1. Spotify -> Qobuz
2. Spotify -> YouTube (try to cleanup the failures). If any Spotify tracks still remain, you may have to find them manually.
3. Qobuz, YouTube -> Local. 

Note that conversions do not always work because identical tracks cannot be found. The best is ISRC matching, which is a unique identifier given to releases. If an exact ISRC match cannot be found, FluentDL will resort to attempted matching looking at metadata, such as titles/artist names/album name/etc. However, this is not perfect and mistakes can occur.

#### Status Codes

After conversion, a result may either be success, warning, or error. Press on the tabs to see the lists:

<img width="507" height="108" alt="image" src="https://github.com/user-attachments/assets/5b93d79c-2e5a-4bd8-9528-a77909b43cb7" />

* Success: An exact match was found using ISRC.
* Warning: An attempted match was made using metadata.
* Error: Both methods above failed, thus no match is found.

The status code colors will remain as notification circles on the corner of the album art (green, yellow, and red respectively).

### Downloading
After using the Convert function to your desire, you may then proceed with downloading. There are two ways to download:

1. Convert output as `local`
2. Download button (equivalent to convert all input sources -> local)

The first option is useful if you only want to download certain sources in the Queue.

After downloading is complete, the queue item will be replaced by the local downloaded track. This allows you to inspect and perform spectral analysis on the downloads or preview them.

Here are the required credentials/accounts for downloading:

<table>
  <tr>
    <td><strong>Service</strong></td>
    <td><strong>Downloads</strong></td>
  </tr>
  <tr>
    <td>Youtube</td>
    <td>No Authentication Required (128 kbps OPUS, similar to 192kbps MP3)</td>
  </tr>
  <tr>
    <td>Deezer</td>
    <td>Free Account (128 kbps MP3), Premium Account (320 kbps MP3 and 16bit/44.1kHZ FLAC)</td>
  </tr>
  <tr>
    <td>Qobuz</td>
    <td>Free Account (30 second preview), Premium Account (up to 24bit/192khz FLAC)</td>
  </tr>
  <tr>
    <td>Spotify</td>
    <td>Not directly available. FluentDL uses automatic matching from other sources</td>
  </tr>
</table>