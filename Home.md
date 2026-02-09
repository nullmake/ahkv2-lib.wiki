# AHKv2-Lib Wiki

Welcome to the official documentation for **AHKv2-Lib**, a collection of high-quality, strictly compliant, and well-tested libraries for AutoHotkey v2.

## Project Goals

- **Strict Compliance**: We aim for 100% adherence to official specifications (e.g., YAML 1.2.2).
- **Quality First**: Every public member is covered by unit tests (TDD) and follows SOLID principles.
- **Portability**: Designed so you can easily pick up specific files and drop them into your project.

## Coding Conventions

To ensure reliability and avoid identifier conflicts in AutoHotkey v2 (which is case-insensitive), we follow these naming rules:

1. **Instance Variables**: Always prefix variables holding class instances with `_` (e.g., `_logger := Logger()`). This prevents overwriting the class reference itself.
2. **Private Members**: Use the `_` prefix for internal class properties and methods (e.g., `this._internalMethod()`).
3. **Casing**: Use **PascalCase** for Class names and **camelCase** (or PascalCase) for methods and properties, following AutoHotkey v2 conventions where appropriate.

## Documentation Map

### [[Utilities]]
The foundation of the library, providing essential functions and system interactions.

#### Core Tools
- [[Logger]]: High-performance log rotation.
- [[Assert]]: xUnit-style assertions.
- [[TestRunner]]: Automated test execution engine.
- [[TestLogger]]: Real-time logging for unit tests.
- [[ServiceLocator]]: Dependency management.

#### System Utilities
- [[Ime]]: Direct control of IME status.
- [[KeyboardHook]]: Low-level keyboard event capture.
- [[KeyEvent]]: Normalized keyboard event data.
- [[Window]]: Window management helpers.

### [[Yaml]]
A robust YAML 1.2.2 parser and serializer.

## Getting Started
For information on how to integrate these libraries into your project, please refer to the [Architecture](https://github.com/nullmake/AHKv2-Lib#architecture) section in the README.
