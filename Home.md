# Spotify Desk Thing Wiki

Welcome to the official documentation for the **Spotify Desk Thing**! This project is a DIY, ESP32-powered desktop accessory that brings your Spotify playback to life with a 2.4" or 2.8" TFT display. It features dynamic color extraction, physical controls, and a smooth, modern UI inspired by the official Spotify experience.

---

## Quick Start Guide

Getting your Desk Thing up and running is a straightforward process:

1.  **Hardware Assembly**: Wire your ESP32 to an ILI9341 TFT display and connect up to 6 tactile push buttons.
2.  **Software Configuration**:
    - Rename `config.h.example` to `config.h`.
    - Input your WiFi credentials and [Spotify Developer Client ID/Secret](https://github.com/imkenough/spotify-deskthing?tab=readme-ov-file#setup-instructions).
3.  **Library Installation**: Ensure you have `TFT_eSPI`, `TJpg_Decoder`, and `ArduinoJson` installed in your Arduino IDE.
4.  **Flash the Firmware**: Upload the `deskthing.ino` sketch to your ESP32.
5.  **One-Time Authentication**: Follow the on-screen instructions to visit the local IP and link your Spotify account. No hardcoded tokens required!

---

## Detailed Documentation

Explore the following pages to understand the inner workings of the project and how to customize it to your needs:

### Core Systems

- **[[Hardware Setup]]**: A complete guide to pin mappings, wiring diagrams for the display and buttons, and power requirements.
- **[[Touchscreen Setup]]**: Wiring and implementing touch controls, including hybrid button/touch support.
- **[[Spotify API Integration]]**: Learn how the device handles the OAuth2 flow, manages token refreshing, and uses the Web API to fetch track metadata and control playback.
- **[[Input Handling]]**: Explains the logic behind button debouncing and the **Command Queue** system that prevents the UI from freezing during network requests.

### Visuals & UI

- **[[UI and Graphics]]**: Deep dive into the rendering engine. Includes details on the JPG decoding process and the **Dynamic Theme Engine** that extracts color palettes from album art in real-time.
- **[[Icon Conversion]]**: Technical details on the `convert_icons.py` script and how to generate your own custom monochrome bitmaps for the UI.

### Extensions

- **[[Modifications]]**: Advanced hardware tweaks, such as replacing buttons with a **Potentiometer** for smooth volume control using rate-limit-safe logic.

---

## Customization Options

The Spotify Desk Thing is highly customizable through code and hardware:

### Software Tweaks (`deskthing.ino`)

- **Refresh Interval**: Change how often the device polls Spotify (default is 2 seconds).
- **Theme Logic**: Adjust the `extractColorsFromAlbumArt()` function to change how vibrant or dark the UI appears.
- **Text Scrolling**: Modify the rendering logic to handle extremely long track titles.

### Hardware Variations

- **Potentiometer Support**: Switch from buttons to a knob for volume control (see [[Modifications]]).
- **Touchscreen Controls**: Use the integrated XPT2046 controller for a button-free or hybrid experience (see [[Touchscreen Setup]]).
- **Rotary Encoders**: With minor code changes, you can use a rotary encoder for track skipping and volume.
- **Larger Displays**: While designed for 320x240, the code can be adapted for larger SPI displays.

---

## Key Features at a Glance

- **Adaptive UI**: The background, progress bar, and accents change color to match the currently playing album.
- **Zero-Config Auth**: Uses a temporary web server on the ESP32 for easy setup on any phone or PC.
- **Asynchronous Commands**: Play/Pause and Skip commands happen in the background, keeping the UI responsive.
- **Low Resource Usage**: Efficiently manages SPI bandwidth and memory to run smoothly on standard ESP32 hardware.
