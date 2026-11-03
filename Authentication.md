Search, matching and every Local tool work without an account. Sign in to a service in **Settings > Authentication** when you need the features below.

| Service | What signing in adds | How to sign in |
| --- | --- | --- |
| [Deezer](#deezer) | Downloads, private playlists, playlist upload | Paste your ARL cookie |
| [Qobuz](#qobuz) | Downloads, private playlists, playlist upload | Paste your user ID and token |
| [Spotify](#spotify) | More reliable matching, private playlists, playlist upload | Your own developer app |
| [TIDAL](#tidal) | Downloads, private playlists, playlist upload | Sign in with your TIDAL account |
| YouTube | Nothing. YouTube needs no account. | |

After you sign in, **Settings > Authentication > Service Access** shows what works with your accounts. Hover over a cell for details.

FluentDL stores your sign-ins only on your PC. Streaming services sometimes change their web players, which can sign you out. If something stops working, check Service Access and the [Issues](https://github.com/DerekYang2/FluentDL/issues) page.

**Contents**
- [Deezer](#deezer)
- [Qobuz](#qobuz)
- [Spotify](#spotify)
- [TIDAL](#tidal)

> [!NOTE]
> The screenshots use Microsoft Edge. Other browsers, especially Chromium-based ones, look much the same.

# Deezer

Deezer uses the `arl` cookie from its website.

1. Sign in at [deezer.com](https://www.deezer.com/).
2. Open the developer tools (F12) and go to the **Application** tab.
3. In the sidebar, expand **Cookies**, then select `https://www.deezer.com`. Expand the dropdown rather than clicking the **Cookies** label.
4. Copy the value of `arl`. It's 192 characters long.
5. Paste it into Settings > Authentication > **Deezer** and press **Save**.

![Deezer ARL in the developer tools](https://github.com/user-attachments/assets/4eaa787a-3275-42be-8b8e-57979f57280b)

| Account | Download quality |
| --- | --- |
| Free | 128 kbps MP3 |
| Premium | 320 kbps MP3 and 16-bit/44.1 kHz FLAC |

ARLs expire after a few weeks or months. When downloads stop working, copy a new one.

# Qobuz

Qobuz uses your user ID and token from its web player:

1. Sign in at [play.qobuz.com](https://play.qobuz.com/).
2. Open the developer tools (F12) and go to the **Application** tab.
3. In the sidebar, expand **Local Storage**, then select `https://play.qobuz.com`.
4. Select the `localuser` entry. Copy its `id` (7 digits) and `token` (86 characters).
5. Paste them into Settings > Authentication > **Qobuz** under **ID** and **Token**, and press **Save**.

![Qobuz ID and token in the developer tools](https://github.com/user-attachments/assets/f308b812-2e47-4888-96a9-459eb9cd6c90)

| Account | Download quality |
| --- | --- |
| Free | 30-second samples only |
| Subscription | Up to 24-bit/192 kHz FLAC |

## Qobuz app ID and secret

Every ID and token belongs to an app ID and secret, the values of the Qobuz web player at the time you signed in. When Qobuz changes the web player's app ID, tokens tied to the old one stop working unless FluentDL still has that old app ID.

> [!TIP]
> On the same day you copy your ID and token, press **Capture Current App ID/Secret**, then **Save**. Your token keeps working after Qobuz changes its app ID, so you don't need to copy a new one.

# Spotify

Search, links and matching work without any setup. FluentDL uses Spotify's web player for them.

Your own Spotify developer app adds:

- More reliable search and matching, because the official API returns each track's ISRC directly. Without it, FluentDL looks ISRCs up one track at a time, which is slower and can be rate limited.
- Private playlists and playlist upload, after you sign in with your Spotify account.

> [!IMPORTANT]
> Since February 2026, Spotify only lets developer apps work for accounts with **Spotify Premium**. With the official API, you can only load playlists that you own or collaborate on.

## 1. Create an app

1. Open the [Spotify developer dashboard](https://developer.spotify.com/dashboard) and press **Create app**.
2. Enter any name and description.
3. For **Redirect URI**, enter the address shown in Settings > Authentication > **Spotify**: `http://127.0.0.1:5543/callback`.
4. Under **Which API/SDKs are you planning to use**, select **Web API**.

<img width="1002" height="204" alt="Redirect URI" src="https://github.com/user-attachments/assets/4e0e9f62-499b-4932-8891-9b137c1c86d4" />

<img width="722" height="208" alt="Web API option" src="https://github.com/user-attachments/assets/e1223ef8-1911-4acf-a009-d85dcf3a5a06" />

## 2. Copy the client ID and secret

1. In the [dashboard](https://developer.spotify.com/dashboard), open your app and press **Settings**.
2. Copy the **Client ID**. Press **View client secret** and copy the **Client Secret**.
3. Paste both into Settings > Authentication > **Spotify** and press **Save**.

![App settings button](https://github.com/user-attachments/assets/033a7805-5a95-4e4a-8f0d-e2f9e78c193f)

![Client ID and secret](https://github.com/user-attachments/assets/e0aa3c32-ee91-499c-9ef4-b15c3b5227c6)

For more detail, see Spotify's [getting started guide](https://developer.spotify.com/documentation/web-api/tutorials/getting-started).

## 3. Sign in for private playlists and uploads

Press **Sign in** under **Sign in (optional)** and approve FluentDL in your browser. FluentDL remembers the sign-in. If your app is in Development Mode, first add your Spotify account under **Settings > Users Management** in your app on the developer dashboard.

Once you're signed in, FluentDL can load your private playlists and upload playlists.

## Web player or official API

| | Web player (no setup) | Official API (your app) |
| --- | --- | --- |
| Needs | Nothing | Spotify Premium and a developer app |
| ISRCs | Looked up one track at a time | Included in every result |
| Playlists | Public playlists | Public playlists, plus private ones you own or collaborate on |
| Reliability | Can break when the web player changes | Stable |

If you have Premium, the official API has no downside.

# TIDAL

Search, links, previews and conversions work without any setup.

Sign in for downloads, private playlists and playlist upload:

1. Open Settings > Authentication > **TIDAL** and press **Sign in**.
2. Sign in to your TIDAL account in the window that opens.
3. If TIDAL blocks that window, press **Open in my browser instead**. After you sign in, the browser lands on a **Page not found** page. That's expected. Copy that page's full address, paste it into FluentDL and press **Finish sign-in**.

FluentDL remembers the sign-in. Press the button again to sign out.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/settings-tidal-signin.png" alt="Sign in for TIDAL downloads dialog" width="474" />

| Account | Download quality |
| --- | --- |
| Free | Can't download |
| Subscription or trial | Up to 24-bit/192 kHz FLAC |

Choose the quality under Settings > Downloads > **Download Quality** > **TIDAL**: AAC 96 kbps, AAC 320 kbps, FLAC 16-bit/44.1 kHz, or the highest FLAC available.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/settings-quality.png" alt="Settings > Downloads > Download Quality" width="774" />

## Optional settings

| Setting | When to use it |
| --- | --- |
| **Override download client ID** | Leave it empty. Only use it if the default sign-in stops working. |
| **Search API** client ID and secret | Only if searches get rate limited. These are separate from your account sign-in and need no redirect URI. |
| **Country** | A two-letter code such as `US` or `GB`. Leave it empty to use your Windows region. |
