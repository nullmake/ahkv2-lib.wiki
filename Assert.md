# Assert Class

A static utility class providing xUnit-style assertion methods for unit testing.

## Static Methods

### `Equal(expected, actual, message := "")`
Checks if two values are equal. String comparison is **case-insensitive**.
- Throws an `Error` if not equal.

### `StrictEqual(expected, actual, message := "")`
Checks if two values are equal. String comparison is **case-sensitive** (uses `==`).

### `True(condition, message := "")`
Asserts that the condition evaluates to true.

### `False(condition, message := "")`
Asserts that the condition evaluates to false.

### `NotEqual(notExpected, actual, message := "")`
Asserts that two values are not equal.

## Example Usage
```autohotkey
Assert.Equal(2, 1 + 1)
Assert.True(FileExist("config.ini"), "Config file must exist.")
```
