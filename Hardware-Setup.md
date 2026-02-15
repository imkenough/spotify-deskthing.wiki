# Hardware Setup

The Spotify Desk Thing is built around the ESP32 and an ILI9341 TFT display. It uses physical buttons for a tactile playback control experience.

## Components
- **Microcontroller**: ESP32 (e.g., DevKit V1)
- **Display**: ILI9341 320x240 TFT (SPI)
- **Buttons**: 6x Momentary Push Buttons

## Pin Definitions

The following pins are defined in `deskthing.ino`:

| Function | ESP32 Pin | Description |
| :--- | :--- | :--- |
| **TFT_LED** | 5 | Backlight control |
| **BTN_VOL_UP** | 25 | Increase volume |
| **BTN_VOL_DOWN** | 26 | Decrease volume |
| **BTN_PREV** | 32 | Previous track |
| **BTN_NEXT** | 33 | Next track |
| **BTN_PLAY_PAUSE** | 27 | Play or Pause |
| **BTN_EXTRA** | 14 | Force refresh track info |

### Display Connection (SPI)
The display pins are typically configured in the `TFT_eSPI` library's `User_Setup.h`. Based on `User_Setup.h.example`:

- **MOSI**: 23
- **SCLK**: 18
- **CS**: 15
- **DC**: 2
- **RST**: 4

## Wiring Notes
- Buttons should be connected between the specified pin and **GND**. The code uses `INPUT_PULLUP`, so no external resistors are required.
- Ensure the display backlight (LED pin) is connected to Pin 5 for software control, or 3.3V for always-on.
