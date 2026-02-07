# Infrastructure Layer

The Infrastructure layer provides essential utilities and cross-cutting concerns that support the core logic of AHKv2-Lib. These components are designed to be lightweight, highly reusable, and independent of external libraries.

## Components

### [[Infrastructure/Logger|Logger]]
A high-performance logging utility that buffers messages in memory and flushes them to rotating files.
- **Key Features**: Automatic file/line capture, log rotation (max files/entries), multiple log levels (Info, Warn, Error).
- **Usage**:
  ```autohotkey
  _log := Logger(A_ScriptDir "\logs")
  _log.Info("Application started")
  ```

### [[Infrastructure/Assert|Assert]]
Provides standardized assertion methods following xUnit patterns for Test-Driven Development.
- **Methods**: `Equal`, `StrictEqual`, `True`, `False`, `NotEqual`.
- **Note**: Throws an `Error` object on failure with detailed expected vs actual messages.

### [[Infrastructure/TestRunner|TestRunner]]
The engine responsible for executing unit tests. It automatically discovers methods starting with `Test_` in target classes.
- **Key Features**: Suite-based reporting, Setup/Teardown support, final summary generation.

### [[Infrastructure/ServiceLocator|ServiceLocator]]
A centralized registry for managing service instances (e.g., sharing a single Logger instance across the app).
- **Usage**:
  ```autohotkey
  ServiceLocator.Register("Logger", _log)
  _log := ServiceLocator.Logger ; Dynamic property access
  ```

### Low-Level Utilities
- **Ime**: Direct control of Input Method Editor (IME) status via Windows Messages.
- **KeyboardHook & KeyEvent**: Encapsulation of `WH_KEYBOARD_LL` for low-level keyboard event capturing and normalization.
- **Window**: Helpers for common window operations like switching (`Next`/`Prev`).

## Naming Conventions
To avoid identifier conflicts in AutoHotkey v2 (which is case-insensitive):
1. **Instances**: Always prefix variables holding class instances with `_` (e.g., `_logger := Logger()`).
2. **Private Members**: Use the `_` prefix for internal class properties and methods.
