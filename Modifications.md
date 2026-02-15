# Modifications & Add-ons

The Spotify Desk Thing is designed to be extensible. One of the most requested features is using a physical knob (potentiometer) for volume control.

## Adding a Potentiometer for Volume

Instead of using the `VOL_UP` and `VOL_DOWN` buttons, you can use a 10k Ohm potentiometer. To protect against Spotify's API rate limits, the code below uses a "settling" delay: it waits until you stop turning the knob before sending the final volume update.

### Hardware Wiring

1.  **Pin 1 (Left)**: Connect to **GND**.
2.  **Pin 2 (Center/Wiper)**: Connect to an ADC-capable pin on the ESP32 (e.g., **GPIO 34**).
3.  **Pin 3 (Right)**: Connect to **3.3V**.

### Required Code Changes

#### 1. Define Variables

Add these at the top of your `deskthing.ino`:

```cpp
#define POT_PIN 34
int targetVolume = -1;
unsigned long lastPotMovement = 0;
const unsigned long POT_SETTLE_TIME = 500; // Wait 500ms after last turn to send API call
```

#### 2. Implement the Handler

Add this function and call it within your main `loop()`:

```cpp
void handlePotentiometer() {
  int raw = analogRead(POT_PIN);
  int mappedVol = map(raw, 0, 4095, 0, 100);

  // 1. Detect significant movement to update the UI immediately
  if (abs(mappedVol - currentVolume) > 2) {
    if (mappedVol != targetVolume) {
      targetVolume = mappedVol;
      lastPotMovement = millis();
      showVolumeOverlay(targetVolume); // Instant UI feedback
    }
  }

  // 2. Wait for the "settling" time before sending to Spotify API
  if (targetVolume != -1 && (millis() - lastPotMovement > POT_SETTLE_TIME)) {
    if (targetVolume != currentVolume) {
      Serial.printf("Pot settled. Setting volume to %d%%
", targetVolume);
      currentVolume = targetVolume;
      queueCommand("volume", "PUT", currentVolume);
    }
    targetVolume = -1; // Reset target
  }
}
```

### Why this approach?

- **Responsiveness**: The UI (`showVolumeOverlay`) updates immediately as you turn the knob, so the device feels snappy.
- **API Safety**: By waiting for `POT_SETTLE_TIME` (e.g., 500ms of inactivity), the device only sends _one_ API request when you've finished adjusting the volume, rather than dozens of intermediate requests that could trigger a rate limit.
- **Stability**: It ignores small ADC fluctuations (jitter) by requiring a change of at least 2% before reacting.
