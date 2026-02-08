# Yaml Class

YAML 1.2.2 compliant parser and serializer for AutoHotkey v2.

## Overview

The `Yaml` class provides high-fidelity parsing and dumping of YAML data. It aims for strict adherence to the YAML 1.2.2 specification, supporting complex structures, block scalars, and JSON-compatible schema typing.

## Design

### Pipeline Architecture

The processing is divided into four symmetrical layers, following the YAML 1.2.2 specification (Chapter 3).

| Layer | Load Phase (Input to Native) | Dump Phase (Native to Output) | Data Structure |
| :--- | :--- | :--- | :--- |
| **Presentation** | **Scanner** | **Presenter (Emitter)** | `Character Stream` / `Token` |
| **Serialization** | **Parser** | **Serializer** | `Event Stream` |
| **Representation**| **Composer** | **Representer** | `Node Graph` |
| **Native** | **Constructor** | (Entry Point) | `AHK v2 Objects` |

### Data Structures

#### 1. Native Objects (AHK v2)
- **Mapping**: Native `Map` object.
- **Sequence**: Native `Array` object.
- **Scalar**: `String`, `Integer`, `Float`, `true`, `false`, `""` (for null).

#### 2. Node Graph (`_Nodes.ahk`)
Represents the data structure after anchor resolution and before type conversion.
- **ScalarNode**: Contains `Tag`, `Value`, and `Style`.
- **MappingNode**: Contains `Tag`, `Anchor`, and `Children` (a list of key-value node pairs to maintain **Key Order**).
- **SequenceNode**: Contains `Tag`, `Anchor`, and `Children` (a list of nodes).

#### 3. Event Stream (`_Events.ahk`)
The serialization tree as defined in Chapter 3.
- **Stream/Document Events**: Start and End markers.
- **AliasEvent**: Contains the `Anchor` name (e.g., `*id001`).
- **ScalarEvent**: Contains `Value`, `Tag`, `Anchor` (&id001), and `Style`.
- **Mapping/Sequence Events**: Start and End markers with `Tag`, `Anchor`, and `FlowStyle`.

#### 4. Token (`_Scanner.ahk`)
The smallest units of the character stream.
- **Token**: `Type` (Indicator, Scalar, Indent, Dedent), `Value`, `Line`, `Column`.

### Anchor and Key Order Handling

- **Anchors & Aliases**:
    - **Load**: `Composer` resolves `AliasEvent` by referencing previously stored nodes identified by anchors in Start/Scalar events.
    - **Dump**: `Serializer` detects duplicate object references in the Node Graph, generates `Anchor` properties for the first occurrence, and `AliasEvent` for subsequent ones.
- **Key Order**:
    - Mapping nodes and events maintain the sequence of entries as they appear in the source or the AHK object. `MappingNode` uses a list of pairs rather than a hash map to preserve this order during serialization.

### Chapter 5 (Character Productions) Scope
To ensure practical performance in AHK v2:
- **Normalization**: All line breaks are normalized to `\n` at the start of processing.
- **Encoding**: Handled by AHK (UTF-8/UTF-16 strings).
- **Indentation**: Strictly enforced as spaces only. Tab characters in indentation triggers a Scan Error.

## Error Handling Design

The library provides clear, actionable error messages to help users distinguish between internal bugs and YAML syntax errors.

### `YamlError` Class
All syntax and processing errors throw a `YamlError` (extending the native `Error` class).
- **Properties**:
  - `Message`: A descriptive explanation of the error.
  - `Line`: 1-based line number where the error occurred.
  - `Column`: 1-based column number.
  - `Snippet`: A brief excerpt from the source text around the error location for context.

### Error Detection Levels
- **Scanner**: Catches illegal characters, tab usage in indentation, and malformed block scalar headers.
- **Parser**: Detects structural violations (e.g., unexpected indentation changes, unclosed flow collections).
- **Composer**: Handles logical errors such as duplicate anchors or unresolved aliases.

## Testing Strategy

To ensure 100% compliance and reliability, a multi-layered testing approach is employed.

### 1. Module-Level Unit Tests (TDD)
Each internal component is tested in isolation to verify its transformation logic:
- **Scanner Tests**: Validate that strings are converted into the correct sequence of tokens (including virtual indent/dedent tokens).
- **Parser Tests**: Validate that token streams produce the expected YAML events.
- **Composer Tests**: Validate the construction of the Node Graph and anchor resolution.

### 2. Error Handling Tests
A dedicated suite of "Negative Tests" ensures that malformed YAML inputs trigger the correct `YamlError` with accurate line and column information.

### 3. Compliance and Integration (YAML Test Suite)
The final `Load` and `Dump` operations are validated against the [official YAML Test Suite](https://github.com/yaml/yaml-test-suite).
- **Roundtrip Validation**: Ensuring that `Load(Dump(obj))` results in an equivalent object.
- **Event-Stream Matching**: Ensuring our Parser produces the exact event sequence specified in the official test cases.

## Public Properties and Methods

(To be generated from JSDoc)

## Usage Examples

(To be generated from JSDoc if provided)
