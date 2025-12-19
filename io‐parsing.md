# Parsing

Three classes have the specific task of parsing a representation of a model entity into that model:
- `IInputReader`
- `IAssemblyParser`
- `IExpressionParser`

Input readers are described on [this page](../io‐reader).

Note that there is currently no text parsing functionality in the model.

## Assembly Parsers

Assembly parsers are the classes that must parse assembly text code into a `Chunk` object understood to its plugin.
They are also responsible for patching binary code according to patch codes their chunks emit.

They dictate the syntax of a certain dialect, and should be called by a reader when an assembly instruction needs to be parsed.

Note that expressions may be embedded into an assembly line.\
It is the task of the reader to parse the expressions and pass a list of them to the assembly parser.\
The parser should recognize the expression pattern (`@$EXPR(n)$@`, where `n` = index of the expression in the list of expressions) in the string passed to it.

## Expression Parsers

Expression parsers are the classes that must parse the textual representation of expressions and build an expression tree.

They enable the reuse of expression syntax across plugins and separate expression parsing from input-specific directive syntax.