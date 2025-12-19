# Input Readers

Input readers are responsible for parsing/translating any number of representations of code into the framework's data model paradigm, whether it be text or assembled code.

While assembly parsers set the dialect of assembly and output formatters set the final format, input readers should focus on the syntax and environment surrounding the assembly code.

This may include preprocessing, function calling, directive execution, managing state, building and verified the symbol table, the expressions, and many more features, or be as simple as adding some syntactic sugar to the raw assembly code.

---

## Architecture Compatibility Testing

Just like formatters, a reader must validate that it is compatible with its assembly parser. However, it must also validate that it supports the specified formatter.

That is the task of the `bool IsCompatibleWithArchitecture(SharedMetaContext)`

## Input Reader Creation

An input reader can only be created within a shared context.

The `static IInputReader Create(SharedMetaContext, Program)` method accepts a meta context and a pre-existing `Program` instance, which are used to create the input reader which is returned.

## Program Deserialization

The input reader does not store its file data directly. Instead, it receives a `Stream` instance that can be read from in the `void ReadProgram(Stream)` method.

This is the method responsible for translating the contents of the stream into data model objects.

Note that the `ReadProgram` method may begin reading from the stream but not manage to finish it (such as if an exception is thrown). It is the task of the caller to handle such a scenario.