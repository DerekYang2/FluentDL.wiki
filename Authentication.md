# Retrieving Tokens
The images below are for Edge, but other browsers, especially Chromium-based should be very similar. 

## Deezer
In order to obtain your Deezer ARL, log into [https://www.deezer.com/](https://www.deezer.com/). Then open Developer Tools, and head to the `Application` tab. In the sidebar, open the dropdown list for `Cookies` and there should be an subitem `https://www.deezer.com/`. Click on the subitem and to find the the `arl` value, which should be 192 characters long. Note that you should open the _dropdown_ for the `Cookies` section, not click on it.

![image](https://github.com/user-attachments/assets/4eaa787a-3275-42be-8b8e-57979f57280b)

## Qobuz
If you can log in with an email (not username) and password, use that directly. Qobuz id and tokens are an alternative method of authentication.

To obtain a Qobuz id and token, log into [https://play.qobuz.com/](https://play.qobuz.com/) and open Developer Tools. Head over the `Application` tab, open the dropdown list for `Local Storage` and click on the subitem `https://play.qobuz.com`. You should then click on the `localuser` JSON object in the viewing window, where you can find the fields `id` (7 digits) and `token` (86 characters). 

![image](https://github.com/user-attachments/assets/f308b812-2e47-4888-96a9-459eb9cd6c90)

## Spotify
FluentDL will automatically grab an access token from your local cookies. However, if you are not logged into the web player or there are auth issues, you may resort to developer API tokens. 

This method is guaranteed to work and is more reliable. These tokens (client ID and client secret) can be created for free through the Spotify Developer Dashboard. 

### Step 1. Create an app
An app provides the `Client ID` and `Client Secret` needed to request an access token by implementing any of the [authorization](https://developer.spotify.com/documentation/web-api/concepts/authorization) flows.

To create an app, go to [your Dashboard](https://developer.spotify.com/dashboard), click on the `Create an app` button and enter the following information:

- App Name: enter any value you wish
- App Description: enter any value you wish
- Redirect URI: Does not matter

Finally, check the Developer Terms of Service checkbox and tap on the `Create` button.

### Step 2. Copy access token
In order to request the access token you need to get your Client_ID and Client Secret:

- Go to the [Dashboard](https://developer.spotify.com/dashboard)
- Click on the name of the app you have just created
- Click on the `Settings` button (upper right)
![image](https://github.com/user-attachments/assets/033a7805-5a95-4e4a-8f0d-e2f9e78c193f)

The Client ID can be found here. The Client Secret can be found behind the `View client secret` link.
![image](https://github.com/user-attachments/assets/e0aa3c32-ee91-499c-9ef4-b15c3b5227c6)

Then, you may enter these two values into FluentDL. 

For more details on obtaining these tokens, visit the [official documentation](https://developer.spotify.com/documentation/web-api/tutorials/getting-started). 
