# Future Ideas and Improvements

---

## Expression Symbols

Currently, a Symbol's value cannot be set to an expression. This would be useful in at least one scenario:
```
  my_str:
    $byte "Hello, world!", 0
    $set str_len = $ - my_str   ; Calculate the length of the string
```

This is an oversight and should be fixed.

## Unit Tests

Poor time and scope management made it unfeasible to write consistent unit tests at the end of the project. Care should be put into writing these sooner rather than later.

## Parsing

There is currently no text parsing functionality in the framework. This is a feature that would be used across input readers, assembly parsers and expression parsers, so it may be a good idea to build some helper methods into the framework.

This work was started in the `TrackingReader.cs` class, which abstracts away new line symbols and keeps track of line and column numbers. It should provide some tokenizing functions (skipping whitespace, reading a simple or qualified name, reading a number, etc.) to ensure some consistency across parsing formats.

There may also be scenarios where isolating parsing behaviour to its own class may be necessary, and this may be explore while further developing the parsing of input readers.

---

## Runtime Reflection and Meta-Entities

There is a foundation for meta-entities, which represent meta-data belonging to a session within the assembler system.

There are currently three planned types:
- Variables: values of types other than `ulong` that can be shared between plugins like global configuration
- Functions: wrappers for function calls, whether those be C# plugin functions or custom functions (such as macros)
- Struct Types: items similar to structs which associates offset values to different fields which, when added to the address of an 'instance' in memory, return the address of the field

This metadata repository could be used by more advanced readers to dynamically expose plugin functions

---

## Serialization Improvements

The current handle system does not allow handle holders (such as label symbols pointing to a chunk) to know when its referred entity has changed.
This means partial reassembly is not feasible, and so the entire program needs to be recompiled until it settles on a value.

Calculating the size and layout of code entities requires recalculating every entity that comes prior, instead of caching work.\
Validation behaviour is also mixed into this process, rendering it slow, error-prone and heavy to write, especially with the many recalculations needed during outputting.

Separating behaviour so that size and layout is a light iterative process (gradually improving and changing only when required) and patching is a heavier one-time validating process would most likely improve performance on larger programs and get rid of issues such as infinite recursion

---

## Entity System Redesign

As mentioned above, including a way for handles to notify their holders when the referred entity changes would be useful.

Reviewing some behaviours like IMergeable and IUniqueEntity may help in improving some code and scenarios.

---

## Orchestrator and Command-Line Interface

Currently only the Model ships with this project.

It was originally also supposed to come with an Orchestrator library responsible for loading plugins, for creating a shared context and the initial input reader, and for saving the output of the output formatter to file, so that external programs could create sessions without needing very specific code.

A command-line interface console app which acts as a wrapper to this library was also supposed to be written. It would have allowed developers to call the assembler like they would other assemblers, specifying assembly dialects, input files, output formats, etc.

---

## Control and Expressions Embedded Language (CEEL) Concept

Many of the ideas in this assembler framework came from the want for an assembler with an expressive interpreted control language capable of dynamically changing the assembled code depending on expressions (à la PHP), like a more versatile preprocessor.

A subset of the language (revolving around expressions) would also be embeddable into the assembly code and lazily evaluated, allowing for more context-aware mathematics than assemblers normally support.

It ended up being too wide a scope for this class, though I would enjoy revisiting it