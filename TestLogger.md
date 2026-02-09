# TestLogger Class

Real-time logger that writes directly to file and standard output without buffering.

## Overview

Immediate logging utility specialized for unit testing. It provides real-time visibility by writing directly to standard output and rotating log files, bypassing any memory buffering. It automatically detects if a debugger is attached to optimize output formatting for environments like VSCode.

## Design

### Immediate Output
To ensure that developers can see the exact progress of tests, especially during long-running suites or when a crash occurs, `TestLogger` bypasses any memory buffering.

### Integration with CLI
By writing to `*` (standard output), this logger allows CLI tools and CI environments to capture and display test progress in real-time.

### Debugger Awareness
Detected once during initialization, the presence of a debugger (via Windows APIs or `/debug` flag) changes the output method to `OutputDebug`. This avoids duplicate newlines in consoles that automatically append them.

## Public Properties and Methods

### `__New(logDir)`
Initializes the logger, detects debuggers, and creates a new log file.
- `logDir`: Directory to store log files.

### `Info(message)`
Logs an informational message.

### `Warn(message)`
Logs a warning message.

### `Error(message, err?)`
Logs an error message.
- `err`: (Optional) Error object to capture stack trace.

### `Flush(trigger := "")`
Provided for compatibility with the production Logger interface. Performs no action as output is immediate.

## Usage Example

```autohotkey
_log := TestLogger(A_ScriptDir "\logs")
_log.Info("Starting test suite...")
```
