# KeyEvent Class

Represents a normalized keyboard event, isolating logic from raw Windows hook data.

## Properties

- `Name`: The AHK-compatible key name (e.g., "a", "Space", "vk1D").
- `IsDown`: `1` if the key is pressed, `0` if released.
- `IsPhysical`: `1` if the event comes from hardware, `0` if it's artificial (injected).

## Constructor

### `__New(name, isDown, isPhysical := 1)`
Creates a new `KeyEvent` instance.
