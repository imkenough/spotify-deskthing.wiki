# Icon Conversion Tool

The `convert_icons.py` script is a utility used to transform standard PNG icons into C-style arrays (XBM format) that can be compiled directly into the ESP32 firmware. This allows the project to display custom icons without needing an SD card.

## How it Works

The script utilizes the **Python Imaging Library (Pillow)** to process images and generate monochrome bitmaps compatible with the `TFT_eSPI` library.

### 1. Image Processing (`png_to_xbm`)
The function `png_to_xbm` performs the following steps:
- **Conversion**: Opens the PNG and converts it to `RGBA` mode.
- **Pixel Analysis**: Iterates through every pixel. A pixel is considered "active" (on) if:
  - It has high opacity (`alpha > 128`).
  - **AND** it is relatively bright (`R`, `G`, or `B > 128`).
  - *Note: This logic is optimized for white icons on transparent backgrounds.*
- **Bit Packing**: It packs every 8 pixels into a single byte, following the XBM standard where the least significant bit represents the first pixel in the group.

### 2. Batch Processing
The script looks for specific files in the `icons/` directory and maps them to the variable names used in `deskthing.ino`:

| Filename | Variable Name |
| :--- | :--- |
| `play.png` | `icon_play` |
| `pause.png` | `icon_pause` |
| `skip_next.png` | `icon_next` |
| `skip_previous.png` | `icon_prev` |
| `shuffle_on.png` | `icon_shuffle` |
| `favorite_on.png` | `icon_heart` |

### 3. Output
The results are written to `icons.h`, wrapped in `#ifndef ICONS_H` guards and marked with `PROGMEM` to ensure they are stored in the ESP32's flash memory rather than RAM.

## Usage

If you want to change the icons:
1.  Place your new 24x24 PNG files in the `icons/` folder using the filenames listed above.
2.  Run the script:
    ```bash
    python convert_icons.py
    ```
3.  Recompile and upload the project to your ESP32.
