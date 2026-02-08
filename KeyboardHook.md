# KeyboardHook Class

An adapter layer that encapsulates the Windows Low-Level Keyboard Hook (`WH_KEYBOARD_LL`).

## Constructor

### `__New(onEventCallback)`
- `onEventCallback`: A function that will be called whenever a keyboard event occurs. It receives a `KeyEvent` object as its only argument.

## Methods

### `Start()`
Begins capturing keyboard input.

### `Stop()`
Releases the hook and stops capturing input.

## Behavior
The `onEventCallback` should return `1` to suppress the key event (prevent it from reaching other applications) or `0` to allow it to pass through.
