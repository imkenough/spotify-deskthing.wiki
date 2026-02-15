# Input Handling

The Desk Thing uses a combination of physical buttons and an asynchronous command queue to ensure the UI remains responsive even during network requests.

## Button Debouncing

To prevent multiple triggers from a single physical press, the `handleButtons()` function uses a `DEBOUNCE_DELAY` of 300ms. It tracks the `millis()` of the last valid press for each button in the `lastButtonPress` array.

## The Command Queue

Spotify API requests can take hundreds of milliseconds, which would freeze the UI if done synchronously during a button press. 

### Structure
- **`SpotifyCommand`**: A struct containing the endpoint, method, and optional volume parameter.
- **`commandQueue`**: A circular buffer with a maximum size of 10.

### Workflow
1.  **Queueing**: When a button is pressed (e.g., Next Track), `queueCommand()` adds the request to the queue and returns immediately.
2.  **Processing**: In the main `loop()`, `processCommandQueue()` checks if there are pending commands.
3.  **Execution**: If a command is found, it is executed one at a time. This prevents "hammering" the Spotify API and allows the UI (like the progress bar or volume overlay) to keep updating smoothly.

## Button Actions

- **Vol Up/Down**: Increments/decrements volume by 10% and shows an overlay.
- **Prev/Next**: Skips tracks.
- **Play/Pause**: Toggles playback state and immediately updates the on-screen icon for instant feedback.
- **Extra Button**: Triggers an immediate `updateTrackInfo()` call, useful if the sync feels laggy.
