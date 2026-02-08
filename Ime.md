# Ime Class

A utility class for direct control and inspection of the Input Method Editor (IME) status.

## Static Methods

### `GetStatus(winTitle := "A")`
Returns the current status of the IME for the specified window.
- `winTitle`: Target window (defaults to the active window).
- **Returns**: `1` if IME is Open (ON), `0` if Closed (OFF).

### `SetStatus(setStatus, winTitle := "A")`
Sets the IME status for the specified window.
- `setStatus`: `1` to open (ON), `0` to close (OFF).
- `winTitle`: Target window (defaults to the active window).
