# Wiki Home

Welcome to the [Solar-Assembler-Fall-2025](https://github.com/Sampl03/Solar-Assembler-Fall-2025) wiki!

## Map

Below is a map of this wiki's pages

---

### What is this project?

This is a project that aims to create an extensible framework for representing and manipulating assembly code as an expressive data structure.

Have a look at the repository [README](https://github.com/Sampl03/Solar-Assembler-Fall-2025/?tab=readme-ov-file#solar-multilingual-assembler)!

---

### Future Improvements

This project is only a starting point, and there are numerous improvements.

More detailed ideas are described [here](./future)

---

### Installation and Setup

There is no special setup for this project other than what is mentioned in the [README](https://github.com/Sampl03/Solar-Assembler-Fall-2025?tab=readme-ov-file#installation)

---

### 6502 Demo
*Main page: [6502 Demo](./demo)*

Since the framework is a tool, it's easier to show that it works by using it to create a demo program.

The demo included in this repository is written in 6502 assembly for the `Easy6502` emulator.\
It loads and displays 32x32 pixel images in the palette implemented by the emulator.

See the [6502 Demo Code Explainer](./demo‐code)\
See the [Python Utilities for Demo](./demo‐utils)

---

### Architectural Concepts
*Main page: [Architectural Concepts](./architecture)*

This section contains information about the framework itself; how code is represented, what expressions and symbols are, and what a session is.

---

### The Entity System
*Main page: [The Entity System](./entitysystem)*

To be more flexible, the framework represents entities and their references as managed objects; nodes and edges in a directed graph.

This is implemented by the entity system, which regroups three classes, one interface and three behaviours.

---

### Input and Output

Four interfaces define contracts for handling data entering and exiting the model.

[`IOutputFormatter`](./io-formatter) is responsible for serializing a model `Program` instance to a specific format

[`IInputReader`](./io-reader) reads a source file and deserializes it into a model through a `Program` instance

[`IAssemblyParser`](./io‐parsing#assembly-parsers) translates assembly code (not directives) from text to dialect-specific `Chunk` instances

[`IExpressionParser`](./io‐parsing#expression-parsers) translates expressions from text to expression trees, allowing the reuse of expression syntax