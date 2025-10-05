# Architecture

This page gives an overview of the core data structure as well as the project structure.

## Code Representation and Data Structure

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