# Utilities

Utilities provide essential functions and cross-cutting concerns that support the core logic of AHKv2-Lib. These components are designed to be lightweight, highly reusable, and independent.

## Core Tools

### [[Logger]]
A high-performance logging utility that buffers messages in memory and flushes them to rotating files.

### [[Assert]]
Provides standardized assertion methods following xUnit patterns for Test-Driven Development.

### [[TestRunner]]
The engine responsible for executing unit tests.

### [[ServiceLocator]]
A centralized registry for managing service instances.

## System Utilities

These utilities provide direct interaction with Windows OS components.

- [[Ime]]: Direct control and inspection of Input Method Editor (IME) status.
- [[KeyboardHook]]: Encapsulation of `WH_KEYBOARD_LL` for low-level keyboard event capturing.
- [[KeyEvent]]: Represents a normalized keyboard event, isolating logic from raw hook data.
- [[Window]]: Helpers for common window management operations.

## Naming Conventions
To avoid identifier conflicts in AutoHotkey v2 (which is case-insensitive):
1. **Instances**: Always prefix variables holding class instances with `_` (e.g., `_logger := Logger()`).
2. **Private Members**: Use the `_` prefix for internal class properties and methods.
