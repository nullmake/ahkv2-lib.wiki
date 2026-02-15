# Yaml Class

YAML 1.2.2 compliant parser and serializer for AutoHotkey v2.

## Overview

The `Yaml` class provides high-fidelity parsing and dumping of YAML data. It aims for strict adherence to the YAML 1.2.2 specification, supporting complex structures, block scalars, and JSON-compatible schema typing.

## Design

### Pipeline Architecture

To address the complexity of YAML 1.2 context-sensitive parsing, the architecture follows a strict compiler-like pipeline, separating lexical analysis (physical) from structural analysis (logical).

| Layer | Component | Input | Output | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **Lexical Analysis** | **RawScanner** | `Char Stream` | `Raw Tokens` | Physical tokenization (Words, Symbols, Whitespace). Context-free. |
| **Layout Analysis** | **LayoutProcessor**| `Raw Tokens` | `Semantic Tokens`| Handles indentation (`INDENT`/`DEDENT`), Flow context, and Simple Key resolution. |
| **Parsing** | **Parser** | `Semantic Tokens`| `Event Stream` | Recursive descent parsing to verify grammar and produce serialization events. |
| **Composition** | **Composer** | `Event Stream` | `Node Graph` | Resolves Anchors/Aliases and builds the object graph. |
| **Construction** | **Constructor** | `Node Graph` | `AHK Objects` | Converts YAML types to native AHK `Map`, `Array`, and scalar types. |

### Component Details

#### 1. RawScanner (`_Scanner.ahk`)
A simple, context-free lexer.
- **Role**: Slices the input string into atomic units.
- **Tokens**: `TEXT`, `INDICATOR` (`-`, `?`, `:`, `[`, `]`, `{`, `}`, `,`, `|`, `>`), `NEWLINE`, `SPACES`, `COMMENT`.
- **Constraint**: Does not track indentation depth or nesting level.

#### 2. LayoutProcessor (New Layer)
The "Smart" filter that bridges the gap between text and structure.
- **Role**: Implements the YAML indentation and scope rules.
- **Logic**:
    - **Indentation**: Consumes `NEWLINE` + `SPACES` to generate `INDENT` (block start) and `DEDENT` (block end) tokens.
    - **Simple Keys**: Buffers tokens to resolve implicit keys (e.g., `key: value`) which requires lookahead.
    - **Context Tracking**: Maintains a stack to distinguish between Block context (newlines matter) and Flow context (`[]`, `{}` - newlines ignored).

#### 3. Parser (`_Parser.ahk`)
A grammar-driven parser.
- **Role**: Consumes structural tokens to generate the Event Stream (YAML Test Suite format).
- **Logic**: Simplified by the LayoutProcessor. It expects sequences like `MAPPING_START -> KEY -> SCALAR -> VALUE -> SCALAR -> MAPPING_END`.

### Data Structures

#### 1. Native Objects (AHK v2)
- **Mapping**: Native `Map` object.
- **Sequence**: Native `Array` object.
- **Scalar**: `String`, `Integer`, `Float`, `true`, `false`, `""` (for null).

#### 2. Node Graph (`_Nodes.ahk`)
Represents the data structure after anchor resolution.
- **ScalarNode**: `Tag`, `Value`, `Style`.
- **MappingNode**: `Tag`, `Anchor`, `Children` (Pairs to preserve key order).
- **SequenceNode**: `Tag`, `Anchor`, `Children`.

#### 3. Event Stream (`_Events.ahk`)
Serialization events (Chapter 3 of YAML Spec).
- `StreamStart`, `StreamEnd`
- `DocumentStart`, `DocumentEnd`
- `MappingStart`, `MappingEnd`
- `SequenceStart`, `SequenceEnd`
- `Scalar`, `Alias`

## Key Challenges & Implementation Strategy

Based on the `yaml-test-suite` and YAML 1.2 specification, the following areas require specific handling:

### 1. Indentation & Tab Characters
- **Challenge**: YAML forbids tabs for indentation but allows them in content.
- **Solution**: `RawScanner` identifies tabs. `LayoutProcessor` throws a `ScanError` if a tab is detected in the leading whitespace of a line within a Block context.

### 2. Simple Key Resolution (Lookahead)
- **Challenge**: In `foo: bar`, `foo` is a key. In `foo bar`, `foo` is just part of a string. This requires looking ahead for the `:` indicator.
- **Solution**: `LayoutProcessor` maintains a "Possible Simple Key" buffer. If it encounters a restricted indicator (like newline or special chars) before `:`, it marks the token as a plain scalar.

### 3. Flow vs Block Context
- **Challenge**: Inside `[ ... ]`, newlines and indentation rules are suspended. `,` becomes a separator.
- **Solution**: `LayoutProcessor` maintains a context stack. When entering Flow context, `INDENT`/`DEDENT` generation is disabled.

### 4. Scalar Formats
- **Plain**: Ambiguous interpretation (e.g., `YES`, `on` in YAML 1.1 vs 1.2).
    - *Strategy*: Parser handles all as strings. Constructor applies schema-based resolution (JSON schema for YAML 1.2).
- **Block Scalars (`|`, `>`)**:
    - *Strategy*: `RawScanner` handles the header (`|2+`) and passes the raw lines. `LayoutProcessor` or specialized helper handles the "Chomping" logic (Clip/Strip/Keep) and indentation stripping.

### 5. Empty Nodes (Implicit Nulls)
- **Challenge**: `key:` (empty value) or `: value` (empty key).
- **Solution**: `Parser` detects missing `SCALAR` tokens in `KEY`/`VALUE` positions and injects synthetic `Scalar(null)` events.

## Error Handling

All errors throw a `YamlError` extending the native `Error`.
- **Properties**: `Message`, `Line`, `Column`.
- **Philosophy**: Errors should pinpoint the exact location (Scanner level) or the structural violation (Parser level).

## Testing

Adopts the [yaml-test-suite](https://github.com/yaml/yaml-test-suite) for compliance.
- **Goal**: Maximize `Pass` rate in the suite.
- **Debug**: `fail_*.log` files are generated for mismatches, containing the full Event Stream trace.