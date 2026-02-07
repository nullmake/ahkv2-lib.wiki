# AHKv2-Lib Wiki

Welcome to the official documentation for **AHKv2-Lib**, a collection of high-quality, strictly compliant, and well-tested libraries for AutoHotkey v2.

## Project Goals

- **Strict Compliance**: We aim for 100% adherence to official specifications (e.g., YAML 1.2.2).
- **Quality First**: Every public member is covered by unit tests (TDD) and follows SOLID principles.
- **Portability**: Designed so you can easily pick up specific files and drop them into your project.

## Documentation Map

### [[Infrastructure|Infrastructure Layer]]
The foundation of the library. Includes essential utilities for logging, testing, and system interaction.
- [[Infrastructure/Logger|Logger]]: High-performance log rotation.
- [[Infrastructure/Assert|Assert]]: xUnit-style assertions.
- [[Infrastructure/TestRunner|TestRunner]]: Automated test execution engine.
- [[Infrastructure/ServiceLocator|ServiceLocator]]: Dependency management.

### [[Yaml_Design|Yaml (Coming Soon)]]
A robust YAML 1.2.2 parser and serializer.

## Getting Started
For information on how to integrate these libraries into your project, please refer to the [Architecture](https://github.com/nullmake/AHKv2-Lib#architecture) section in the README.