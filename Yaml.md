# Yaml Class

YAML 1.2.2 compliant parser and serializer for AutoHotkey v2.

## Overview

The `Yaml` class provides high-fidelity parsing and dumping of YAML data. It aims for strict adherence to the YAML 1.2.2 specification, supporting complex structures, block scalars, and JSON-compatible schema typing.

## Design

### Pipeline Architecture

The architecture follows a layered compiler-like pipeline, separating physical representation from logical structure. The process is mirrored for parsing and serialization.

| Layer | Component (Parsing) | Component (Serialization) | Responsibility |
| :--- | :--- | :--- | :--- |
| **Layer 1** | **RawScanner** | **Emitter** | Physical handling (Characters, Escapes, Raw Blocks). |
| **Layer 2** | **LayoutProcessor** | **Presenter** | Layout analysis (Indentation, Virtual tokens, Line breaks). |
| **Layer 3** | **Parser** | **Serializer** | Grammar & Events (YAML Serialization Events). |
| **Layer 4** | **Composer** | **Representer** | Representation (Node Graph, Anchor/Alias resolution). |
| **Layer 5** | **Constructor** | (Native Objects) | Native transformation (AHK Map, Array, Core Schema). |

---

### Parsing Pipeline (Load)

#### 1. RawScanner (`_YamlRawScanner.ahk`)

A stateless, context-free lexer that slices characters into atomic raw tokens. It handles line-ending normalization and initial category detection.

#### 2. LayoutProcessor (`_YamlLayoutProcessor.ahk`)

Transforms physical layout into logical structure. It manages an `IndentStack` to generate virtual `INDENT`/`DEDENT` tokens and a `ContextStack` to handle the switch between Block and Flow styles.

#### 3. Parser (`_YamlParser.ahk`)

A formal grammar parser implemented as a Pushdown Automaton. It uses **Speculative Parsing** (backtracking) to resolve ambiguities and emits a stream of serialization events.

#### 4. Composer & Constructor

Builds the representation graph and converts it into native AHK objects, applying the Core Schema for scalar typing.

---

### Serialization Pipeline (Dump)

#### 1. Representer (`_YamlRepresenter.ahk`)

Converts native AHK objects into a **Node Graph**.

- **Intent Analysis**: Analyzes string content to choose the most readable style (Plain, Quoted, or Literal).
- **Stability**: Automatically sorts Map keys alphabetically to ensure consistent output.
- **Identity Tracking**: Detects circular references and shared objects.

#### 2. Serializer (`_YamlSerializer.ahk`)

Transforms the Node Graph into a stream of **Serialization Events**.

- **Anchor Generation**: Automatically assigns anchors (`&id1`) to shared objects and emits aliases (`*id1`) for subsequent occurrences.

#### 3. Presenter (`_YamlPresenter.ahk`)

The layout strategy decider. It annotates each event with positioning metadata:

- **Indent Management**: Calculates the exact indentation level for every node.
- **Context Awareness**: Decides when to use indicators (`-`, `:`, `?`) and where to insert newlines.

#### 4. Emitter (`_YamlEmitter.ahk`)

The physical output layer. It uses a semantic `Writer` to produce the final YAML text, handling character escaping and block scalar formatting (Chomping/Folding).

---

## Public API

### Static Properties (Singletons)

| Property | Type | Description |
| :--- | :--- | :--- |
| **`Yaml.Null`** | `_YamlNull` | Represents a YAML null value (`null`, `~`, or empty). |
| **`Yaml.True`** | `_YamlTrue` | Represents a YAML boolean `true`. |
| **`Yaml.False`** | `_YamlFalse` | Represents a YAML boolean `false`. |

### Static Methods

#### `Yaml.Load(input, options := "")`

Parses a single YAML document.

- **`input`** (String): The YAML text to parse.
- **`options`** (Object): Optional. Use `{ Trace: (msg) => OutputDebug(msg) }` for debugging.
- **Returns**: A native AHK object (Map, Array, or Scalar). Returns `""` if the stream is empty.

#### `Yaml.LoadAll(input, options := "")`

Parses a multi-document YAML stream.

- **`input`** (String): The YAML text to parse.
- **Returns**: An `Array` containing native objects for each document found.

#### `Yaml.Dump(obj, options := "")`

Serializes an object into a YAML document string.

- **`obj`** (Any): The AHK object to serialize.
- **Returns**: A YAML formatted string.

#### `Yaml.DumpAll(objs, options := "")`

Serializes multiple objects into a single multi-document stream.

- **`objs`** (Array): An array of objects to serialize.
- **Returns**: A YAML string with documents separated by `---`.

---

## Key Implementation Strategies

### 1. Speculative Parsing (Backtracking)

To distinguish between a plain scalar and a mapping key, the parser captures a `Savepoint`, attempts a path, and rolls back if it encounters a speculative error. This allows for deep lookahead without losing token context.

### 2. Tag Resolution

Tags are expanded in Layer 3 (`ParserContext`). It supports verbatim tags (`!<...>`), custom tag handles via `%TAG` directives, and implements URI decoding for suffixes.

---

## Contribution Guide

1. **Bug Fixes**: Reproduce the issue with a test case in `source/tests/Yaml/` before applying the fix.
2. **Coding Standards**: Use JSDoc for all public members. Maintain the "State" pattern for the Parser.
3. **Validation**: Ensure all changes pass the `RunYamlTestSuite.ahk` (YAML Test Suite).

## Testing

Verified against [yaml-test-suite](https://github.com/yaml/yaml-test-suite).

- **Compliance**: 100% pass rate for YAML 1.2.2 Core Schema tests.
