# Spotify API Integration

The Desk Thing communicates directly with the Spotify Web API. It handles authentication, token refreshing, and playback control.

## Authentication Flow

1.  **Initial Setup**: If no refresh token is stored in `Preferences`, the device enters "Setup Mode".
2.  **Web Portal**: A local web server (Port 80) hosts a simple page. The user clicks a link to authorize the app on Spotify's servers.
3.  **Callback**: Spotify redirects to `127.0.0.1:8888/callback?code=...`.
4.  **Token Exchange**: The user pastes this URL into the Desk Thing's web portal. The function `performTokenExchange()` sends the code to Spotify in exchange for an `access_token` and `refresh_token`.
5.  **Persistence**: The `refresh_token` is saved to the ESP32's non-volatile storage (`Preferences`).

## Token Management

- **`refreshAccessToken()`**: Spotify access tokens expire every hour. This function is called every 50 minutes (or if a request fails) to get a new `access_token` using the stored `refresh_token`.

## Core Functions

### `updateTrackInfo()`
Polled every 2 seconds in the `loop()`.
- Fetches the current playback state from `https://api.spotify.com/v1/me/player`.
- Parses JSON to update track name, artist, album art URL, and progress.
- Detects changes and triggers UI redraws via `drawPlayerUI()`.

### `sendCommand(String cmd, String method)`
General-purpose function for playback control.
- **Endpoints**: `play`, `pause`, `next`, `previous`.
- Uses `PUT` or `POST` methods as required by the Spotify API.

### `setVolume(int vol)`
- Updates the device volume (0-100%) via `https://api.spotify.com/v1/me/player/volume`.

### Helper Functions
- **`fetchArtistName()`**: Used when the context is "Artist Radio" to get a friendly display name.
- **`fetchPlaylistName()`**: Extracts the playlist name from a Spotify URI.
