# UI and Graphics

The Desk Thing features a custom UI designed to be readable from a distance, with a color scheme that adapts to the music you are listening to.

## Rendering Engine
- **Library**: `TFT_eSPI` for low-level drawing.
- **Image Decoding**: `TJpg_Decoder` is used to fetch and render JPG album art.
- **Screen Rotation**: Set to 3 (Landscape).

## Dynamic Color Extraction

One of the project's highlights is the `extractColorsFromAlbumArt()` function.

1.  **Sampling**: After the album art (300x300 scaled down to 150x150) is drawn, the function samples pixels in a grid across the image.
2.  **Vibrance Calculation**: For each sample, it calculates "vibrance" based on the difference between the maximum and minimum RGB components.
3.  **Palette Generation**:
    - **`BG_DARK`**: A darkened version of the average color (80% of average).
    - **`CARD_BG`**: A slightly lighter version for UI elements (60% of average).
    - **`ACCENT_COLOR`**: The most "vibrant" color found, used for progress bars and highlights.
    - **`PROGRESS_BG`**: A very dark base for the progress bar (30% of average).

## Key UI Functions

### `drawPlayerUI()`
The main rendering loop for the playback screen.
- Redraws the background and controls panel.
- Displays album art.
- Renders the track name (Font 4) and artist name (Font 2).
- Handles text wrapping for long track titles.

### `downloadAndDisplayAlbumArt(String url)`
- Downloads the album art JPG via HTTP.
- Uses a local buffer to cache the image.
- Only redownloads if the URL has changed.

### `updateProgressBar()`
- Updates the progress bar at the bottom of the screen.
- Only redraws the specific area to prevent flickering.

### `showVolumeOverlay(int vol)`
- Pops up a temporary rounded rectangle showing the current volume percentage.

## Icons
Monochrome icons (Play, Pause, Next, Prev, etc.) are stored as 1-bit XBM-style bitmaps in `icons.h`. They are rendered using `tft.drawXBitmap()`, allowing them to be colored dynamically (usually white `0xFFFF`) while maintaining transparency for the background.
