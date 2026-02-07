# AHKv2-Lib Wiki

Welcome to the official documentation for **AHKv2-Lib**, a collection of high-quality, strictly compliant, and well-tested libraries for AutoHotkey v2.

## Project Goals

- **Strict Compliance**: We aim for 100% adherence to official specifications (e.g., YAML 1.2.2).
- **Quality First**: Every public member is covered by unit tests (TDD) and follows SOLID principles.
- **Portability**: Designed so you can easily pick up specific files and drop them into your project.

## Documentation Map

### [Infrastructure Layer](Infrastructure)
The foundation of the library. Includes essential utilities for logging, testing, and system interaction.
- [Logger](Infrastructure/Logger): High-performance log rotation.
- [Assert](Infrastructure/Assert): xUnit-style assertions.
- [TestRunner](Infrastructure/TestRunner): Automated test execution engine.
- [ServiceLocator](Infrastructure/ServiceLocator): Dependency management.

### [Yaml (Coming Soon)](Yaml_Design)
A robust YAML 1.2.2 parser and serializer.

## Getting Started
For information on how to integrate these libraries into your project, please refer to the [Architecture](https://github.com/nullmake/AHKv2-Lib#architecture) section in the README.