# Architecture

This page gives an overview of the core data structure as well as the project structure.

## Code Representation and Data Structure

### Entity System
*Main page: [The Entity System](/The-Entity-System)

Above all, every class meant to be manipulated in the data model must participate in the entity system as a `ModelEntity`.

### The Input-Model-Output Pipeline

Fundamentally, a single session will have a singular input source and a singular output destination.

---

The input source is read as a stream of bytes by an `InputReader`, which must construct a valid data model.

The output destination is written as a stream of bytes by an `OutputFormatter`, which must convert the data model into the desired format.

Behaviour specific to an assembly dialect must be handled by implementations of the `AssemblyParser` class.

Expression parsing must be handled by implementations of the `ExpressionParser` class.

---

All top-level components must agree on compatibility for a session to be valid. The `AssemblyParser` dictates its own architecture via an `ArchitectureSpecs` record. `InputFormatter` and `OutputFormatter` must then both accept this architecture.

If all components are compatible, then the `OutputFormatter` will provide a `Program` instance for the `InputReader` to add to. The `AssemblyParser` will provide `Chunk` class implementations as well as byte-patching utilities. `InputReader` must be able to parse expressions where supported by calling into an `ExpressionParser`.

### The `Program`

A `Program` represents the `Context` to which at least the following four `EntityManager` instances belong:
| Manager | Description |
|---|---|
| `CodeEntities` | Contains the `Section`, `Fragment` and `Chunk` instances which represent the code of a program in the model |
| `Meta` | Contains data model only function and variable hooks for run-time accessibility |
| `Symbols` | Contains entities that represent Symbols |
| `Expressions` | Contains expressions used within the program |

It is created by the `OutputFormatter`

```
Program
|-- Plugin Data
|   |-- Input Readers
|   |-- Output Formatters
|   |-- Symbol Extensions
|   |-- Expression Extensions
|   |-- Section Extensions
|   |-- Block Extensions
|   |-- Opcode Databases
|   |-- Functions
|   `-- Variables
|-- Bookkeeping
|   |-- Mandatory Configuration
|   |-- Namespace Table
|   |-- Symbol Table
|   |-- Type Symbol Table
|   `-- Expression/Relocation Table
`-- Sections
    |-- Section Metadata
    |   |-- Virtual Address
    |   |-- Declarative?
    |   |-- Padding Value
    |   `-- Alignment
    `-- Chunks
        |-- Assembly Statement
        `-- Arbitrary Binary
```

A program is a grouping of sections (which describe what to load into memory), built-in and plugin data (which are accessible to the interpreter), and book-keeping data (which allows easy access to all elements in the data structure).

Input readers take representations of programs or their sub-elements and turns them into objects that fit into this data structure.

Output formatters take this data structure (or its sub-elements) and turns it into other representations.

---

### Code Constructs

#### Chunks

Representations of data to be loaded in memory.

Each implementation of the Chunk type must provide methods to convert it to binary data.

#### Sections

Sections regroup multiple chunks and are the smallest units of relocatable data (in formats that support relocation).

They also contain metadata about themselves and how to handle the data they contain, such as:
- Where the section expects to be loaded
- What the section is called
- What type of data it contains (declarations or actual data?)
- How matching sections should be merged
- etc.

A Section's metadata is kept open since different formats may find more or less data useful.


### Interpreter Constructs

#### Types

The set of classes used to implement the central data structure enable common ground between all of its users.\
It provides consistent syntax, expressiveness and functionality to programmers, and enables the interpreter to work both with built-in systems and plugin extensions without having to constantly modify the core.

**NOTE**\
The interpreter's type system should not be confused with the "type symbols" that it can handle, which are described below.

#### Variables

Variables, distinct from symbols, are non-numerical metadata stored by the interpreter for any purpose, such as configuration.

#### Functions

Functions are callables that the interpreter can access directly.

Functions have names and parameter types which uniquely represent them.\
If a match is found, the return type may also be used to decide what action to take.

**EXAMPLE**\
Most directives in the interpreter are actually function calls, and this system also replaces the concept of "macros".\
Functions which return elements of the data structure (Section, Chunk, Symbol/Register/Literal Expressions, etc.) can be embedded into assembly code, and they will be run at the appropriate time

#### Extensions

#### Opcode Databases


### Book-keeping constructs

#### Expressions and Relocation

#### Symbols and Type Tables

#### Namespaces

## Program Structure

The repository's code is split into 3 wide groups:
| Folder             | Description |
|--------------------|-------------|
| `Snake`            | The Snake Demo Game (1 6502 assembly project) |
| `Emulator`         | The Demo Emulator (1 C# project) |
| `SolarMLAssembler` | The Assembler (5 C# projects) |

### Snake Demo Game and Demo Emulator

*Main Page: [Demo Emulator and Snake](../Demo-Emulator-and-Snake)*

These two folders serve to demonstrate the functionality of the assembler.

Together they implement a rudimentary 6502 emulator and a snake game written in 6502 assembly.

The assembler should be able to take the Snake source code and generate a ROM that the emulator can run.

### The Assembler

The assembler and every component that directly works with is are included in one solution (`SolarMLAssembler.sln`).

```
SolarMLAssembler
|-- SolarMLAssembler.sln
|-- Demo (WIP)
`-- Solar.Asm
    |-- CLI
    |-- Engine
    |   |-- Model
    |   `-- Orchestrator
    `-- Plugin
        `-- CEEL
```

#### Solar.Asm.Engine.Model

*Assembly File:* `sasmmodel.dll`

This project is the core of the assembler, regrouping all classes and interfaces that make up the internal data model.

This is what plugins should be developed against, acting as a sort of SDK.

It and plugins using it should not directly access the "external" world, and should instead rely on depency injections from the Orchestrator

#### Solar.Asm.Engine.Orchestrator

*Assembly File:* `sasmlib.dll`

This is the library of code which is responsible for bridging the "external" and "model".

It provides a public API as a class library which other programs can use.

Its tasks include:
- Loading plugins
- Loading arbitrary files (binary, source, etc.)
- Saving arbitrary files (object, executable, etc.)
- Providing logging and error handling

Plugins should NOT use this library directly.

#### Solar.Asm.Plugin.CEEL

*Main Page: [CEEL Overview](../CEEL-Overview)*

*Assembly File:* `CEEL.plugin.dll`

This is a plugin that implements the CEEL interpreter and assembler as an Input Reader.

It's quite large and polyvalent, but is now technically also completely optional, if we wish for a simpler interpreter.\
This project will still implement a portion of the CEEL interpreter, but I hope this may be an interesting feature in the future.

#### Solar.Asm.CLI

*Main Page: [Command Line Usage](../Command-Line-Usage)*

*Assembly File:* `sasm.exe`, `sasm.dll`

Since the Orchestrator library (`sasmlib.dll`) is not an executable, it requires some other program to call it.

This project simply implements a command-line interface that assembly programmers can use themselves.

#### Demo

*Assembly File:* `Demo6502.plugin.dll`

This project implements both a parser for the MOS 6502 instruction set as well as an output formatter for the custom ROM format used by the emulator