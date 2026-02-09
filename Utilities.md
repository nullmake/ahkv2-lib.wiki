# Utilities

Utilities provide essential functions and cross-cutting concerns that support the core logic of AHKv2-Lib. These components are designed to be lightweight, highly reusable, and independent.

## Core Tools

- [[Logger]]: High-performance logging utility with memory buffering and automatic file rotation.
- [[Assert]]: Standardized assertion methods following xUnit patterns for TDD.
- [[TestRunner]]: Engine for executing automated test suites and generating reports.
- [[TestLogger]]: Specialized logger for unit testing with immediate stdout and file output.
- [[ServiceLocator]]: Centralized registry for application services and dependency management.

## System Utilities

These utilities provide direct interaction with Windows OS components.

- [[Ime]]: Direct control and inspection of Input Method Editor (IME) status.
- [[KeyboardHook]]: Encapsulation of `WH_KEYBOARD_LL` for low-level keyboard event capturing.
- [[KeyEvent]]: Represents a normalized keyboard event, isolating logic from raw hook data.
- [[Window]]: Helpers for common window management operations.
