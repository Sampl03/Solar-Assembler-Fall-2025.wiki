# Output Formatters

Output formatters set the output format a session is to be built upon.

In that respect, they provide `Program` instances that are compatible with themselves, and those `Program` instances must provide `Section` and `Symbol` instances which hold the metadata needed for the formatter to serialize properly.

## Methods

The `IOutputFormatter` interface defines six methods.

### Architecture Compatibility Testing

Implemented by `static bool IsCompatibleWithArchitecture(ArchitectureSpecs)`, this static method accepts an `ArchitectureSpecs` instance, which describes an assembly dialect and is returned by an `IAssemblyParser` object, and must return whether or not the formatter can handle this architecture.

### Session Creation

A formatter can only be created with an assembly parser, which creates a shared context.

The `static SharedMetaContext Create(IAssemblyParser)` method is responsible for creating this shared context combining the parser and a new instance of the formatter.

### Program Creation

Every `IInputReader` must have a `Program` object to build its data model. It is the task of the formatter to create a `Program` insance on command.

All `Program` instances created by the formatter must be compatible and mergeable (unless a format does not support merging for some reason)

### Program Serialization

Once a program is finalized, it can be sent to the `void EmitProgram(Program, in Stream)` method for serialization.

The method must receive a `Stream` instance that can be written to. The serialized result will be output to the stream.

Note that the `EmitProgram` method may begin writing to the stream but not manage to finish it (such as if an exception is thrown). It is the task of the caller to handle such a scenario.

### Plugin-dependent Symbol Logic

The methods `bool AreSymbolsEquivalent(Symbol, Symbol)` and `void MergeSymbols(Symbol, Symbol)` determine merge behaviour between equivalent symbols when at least one has a binding type of `PLUGIN`.

These methods are called automatically by the `Symbol` class during merge checks, and should not be called otherwise.

`AreSymbolsEquivalent` should return `true` if and only if the symbols need to merge (or cannot coexist).

`MergeSymbols` is tasked with the actual merging logic, whether that be keeping one or the other symbol, or doing a mix of both of them.