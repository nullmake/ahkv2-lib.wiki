# Logger Class

The `Logger` class provides a robust logging system with memory buffering and automatic file rotation.

## Constructor

### `__New(logDir, maxEntries := 1000, maxFiles := 30, enabled := true)`
Initializes a new logger instance.
- `logDir`: Path to the directory where log files will be saved.
- `maxEntries`: Maximum number of log lines kept in memory before the oldest is removed.
- `maxFiles`: Maximum number of historical log files to retain.
- `enabled`: Initial logging state.

## Methods

### `Info(message)`
Logs an informational message.

### `Warn(message)`
Logs a warning message and triggers an immediate `Flush`.

### `Error(message, err?)`
Logs an error message. If an `Error` object is provided, it captures the stack trace and error details. Triggers an immediate `Flush`.

### `Flush(trigger := "MAN")`
Writes the current memory buffer to a file.
- `trigger`: A short string used in the filename to identify the cause of the flush (e.g., "ERR", "WRN", "MAN").

## Naming Convention Note
To avoid conflicts with the class name, always prefix the instance with `_`:
```autohotkey
_log := Logger(A_ScriptDir "\logs")
_log.Info("Service Started")
```
