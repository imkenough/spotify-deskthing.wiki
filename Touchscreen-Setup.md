# Touchscreen Setup

Most ILI9341 displays come with an integrated **XPT2046** resistive touch controller. While the base project uses physical buttons, you can easily enable touch for a cleaner look or a "hybrid" setup.

## Touch Wiring

The touch controller uses the same SPI bus as the display but requires its own **Chip Select (CS)** pin and an optional **Interrupt (IRQ)** pin.

| Touch Pin | ESP32 Pin | Description                      |
| :-------- | :-------- | :------------------------------- |
| **T_CLK** | 18        | Shared SPI Clock                 |
| **T_CS**  | 21        | Touch Chip Select (Customizable) |
| **T_DIN** | 23        | Shared SPI MOSI                  |
| **T_DO**  | 19        | Shared SPI MISO                  |
| **T_IRQ** | 22        | Optional Touch Interrupt         |

### Enabling Touch in `TFT_eSPI`

In your `User_Setup.h` (or within the project's configuration), ensure the touch CS pin is defined:

```cpp
#define TOUCH_CS 21
```

---

## Code Implementation

### 1. Calibration

Before using the touchscreen, you must calibrate it. `TFT_eSPI` includes a `calibrateTouch` function. Once calibrated, you can store the calibration data in `Preferences` so you don't have to do it every boot.

### 2. Basic Touch Logic

Add this to your `loop()` to detect presses:

```cpp
uint16_t t_x = 0, t_y = 0;
if (tft.getTouch(&t_x, &t_y)) {
  // Check if press is in the "Pause" area (e.g., center of screen)
  if (t_x > 140 && t_x < 180 && t_y > 180) {
     queueCommand(isPlaying ? "pause" : "play", "PUT");
  }
}
```

---

## Hybrid vs. Touch-Only

### Option A: Hybrid Setup (Best of both worlds)

In a hybrid setup, buttons are used for primary controls (Volume, Next/Prev) while the touchscreen is used for contextual actions:

- **Tap Album Art**: Force refresh track info.
- **Tap Progress Bar**: Seek to a specific part of the song (requires Spotify Premium).
- **Double Tap**: Toggle Play/Pause.

### Option B: Touch-Only Setup

Eliminate physical buttons entirely. The bottom control panel in the UI is already laid out like a touch interface:

- **Mapping**: Divide the bottom 60px of the screen into 5 zones.
- **Zones**: Map each zone to the corresponding icon (Shuffle, Prev, Play/Pause, Next, Heart).

### Calibration Data Snippet

To avoid manual calibration every time, use this standard block in `setup()`:

```cpp
uint16_t calData[5] = { 275, 3620, 264, 3532, 1 };
tft.setTouch(calData);
```

_(Note: Calibration values vary by screen; run the `TFT_eSPI` calibration sketch to find yours.)_
