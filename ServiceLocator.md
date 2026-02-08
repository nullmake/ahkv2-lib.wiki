# ServiceLocator Class

A centralized registry for application services, allowing components to decouple service creation from their usage.

## Static Methods

### `Register(name, serviceInstance)`
Registers a service instance.
- `name`: A unique string identifier for the service (e.g., "Logger").
- `serviceInstance`: The object instance to register.
- **Dynamic Access**: Once registered, the service can be accessed directly as a property: `ServiceLocator.Logger`.

### `Get(name)`
Retrieves a registered service instance.
- `name`: The service identifier.
- Throws an `Error` if the service is not registered.

### `Reset()`
Clears all registered services and removes dynamic properties. Primarily used to ensure isolation between unit tests.

## Usage Example
```autohotkey
ServiceLocator.Register("Logger", Logger(A_ScriptDir "\logs"))

; Access via dynamic property (Recommended)
_log := ServiceLocator.Logger
_log.Info("Service accessed")
```
