# TestLogger Class

A specialized logging utility designed for unit testing, providing real-time output without buffering.

## Overview

Unlike the standard `Logger` class which buffers messages for performance and only flushes on errors, `TestLogger` is built for visibility during development. It writes every message immediately to both a log file and the standard output (stdout).

## Design

### Immediate Output
To ensure that developers can see the exact progress of tests, especially during long-running suites or when a crash occurs, `TestLogger` bypasses any memory buffering.

### Integration with CLI
By writing to `*` (standard output), this logger allows CLI tools and CI environments to capture and display test progress in real-time.

## Public Properties and Methods

### `__New(logDir)`
- `logDir`: The directory where test logs will be stored. Each session creates a new file named `test_yyyyMMdd_HHmmss.log`.

### `Info(message)`
Writes an informational message to stdout and file.

### `Warn(message)`
Writes a warning message.

### `Error(message, err?)`
Writes an error message. If an `Error` object is provided, it captures the stack trace and error details.

### `Flush()`
This method exists for interface compatibility with the standard `Logger` but performs no action since output is immediate.

## Usage Example

```autohotkey
_log := TestLogger(A_ScriptDir "\logs")
_log.Info("Starting test suite...")
```
