# Architectural Concepts

This page covers the core concepts of the architecture of the assembler framework

## Sessions and Shared Context

An instance of the pipeline from input file(s) to output file is called a Session.

Sessions hold a session context of type `SharedMetaContext`, which regroups three objects:
- An [`IAssemblyParser`](/io‐parsing#assemblyparser), which dictates the assembly syntax and mnemonics (dialect), creating `Chunk` instances
- An [`IOutputFormatter`](/io‐formatter), which dictates the output format and provides `Program` instances
- An [`EntityManager`](/entitysystem#entitymanager) for [`MetaEntity`](#meta-entities-and-reflection), which provide runtime reflection information on variables, functions and struct types accessible to the assembler.

## Representation of Code

### Chunks

### Sections and Fragments

## Symbols and Expressions

### Built-ins

## Meta-Entities and Reflection
