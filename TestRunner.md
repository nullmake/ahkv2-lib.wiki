# TestRunner Class

An engine for executing automated test suites and generating reports.

## Constructor

### `__New(logSvc)`
- `logSvc`: An instance of the `Logger` class used for reporting.

## Methods

### `Run(testSuite)`
Executes all methods starting with `Test_` in the provided class instance.
- **Workflow**: Calls `Setup()` before each test and `Teardown()` after each test if they exist.
- Returns `true` if all tests passed, `false` otherwise.

### `PrintFinalSummary()`
Logs a formatted summary table of all executed suites, including pass/fail counts and total results.

## Example
```autohotkey
_runner := TestRunner(_log)
_runner.Run(MyTestClass())
_runner.PrintFinalSummary()
```
