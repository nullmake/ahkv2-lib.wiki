# Utilities

Utilities provide essential functions and cross-cutting concerns that support the core logic of AHKv2-Lib. These components are designed to be lightweight, highly reusable, and independent.

## Components

### [[Logger]]
A high-performance logging utility that buffers messages in memory and flushes them to rotating files.
- **Key Features**: Automatic file/line capture, log rotation, multiple log levels.

### [[Assert]]
Provides standardized assertion methods following xUnit patterns for Test-Driven Development.

### [[TestRunner]]
The engine responsible for executing unit tests.

### [[ServiceLocator]]
A centralized registry for managing service instances.

### Low-Level Utilities
- [[Ime]]: Direct control of IME status.
- [[KeyboardHook]] & [[KeyEvent]]: Encapsulation of low-level keyboard events.
- [[Window]]: Helpers for window operations.

## Naming Conventions
To avoid identifier conflicts in AutoHotkey v2 (which is case-insensitive):
1. **Instances**: Always prefix variables holding class instances with `_` (e.g., `_logger := Logger()`).
2. **Private Members**: Use the `_` prefix for internal class properties and methods.