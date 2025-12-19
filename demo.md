# 6502 Demo

In order to test the framework, a short 6502 demo was written for the `Easy6502` emulator.

It displays 32x32 images by copying them from the images section to the emulator's memory-mapped screen area.

The program model is created programmatically through the `DemoCLI` project, using classes provided by the `Demo6502` project

## DemoCLI

This project creates a shared context and a program, populates the data model, and outputs it to a file.

A thorough breakdown of the test program is provided in this [explainer](./demo‐code), while this page delves into the 6502 plugin classes.

## Demo6502

The 6502 plugin supports only a flat binary file format for output. It also does not have a functional input reader, so its data model must be built externally.

### The Program

The `Mos6502Program` class is very simple, as its `CreateOrGetSection` method does not do any configuration string parsing. It uses default behaviour for everything else

### Chunks, Patches and the Instruction Table

The `Mos6502Parser` is not currently able to parse text, but can apply patching, which is used later by the formatter.

Instead of creating different chunk classes for every type of instruction, `Mos6502Chunk` stores a layout type, an optional operand expression, and a pair of opcodes to choose from depending on layout.

| Layout Types | Description |
|---|---|
| Implied / Accumulated | There is no operand and the instruction is a single byte long. |
| Immediate | There is a single 8-bit value for the operand succeeding the opcode. |
| Address | There is a 16-bit value, usually an address, succeeding the opcode. |
| Relative | The operand is a 16-bit address, but its representation is a signed byte offset from the start of the next instruction, used for branching instructions |
| Mixed | The chunk may behave as an Immediate or Address, depending on the size of the operand.\* |

\* For example, the `LDA` (load to accumulator) instruction can take a full 16-bit address with opcode `0xA9`, but if the value on the first page (the zero page), it can instead store an 8-bit partial address with opcode `0xA5` (zero-page addressing)

The emitted patch codes for chunks with expression operands will be one of `Mos6502_word` (Word), `Mos6502_addr` (Address) or `Mos6502_rel` (Relative)

#### `Mos6502InstructionTable.cs`

This file and its main class hold a mapping table of instructions, as seen below.\
It allows searching instructions by addressing mode, mnemonic, or opcode, and is used greatly in the demo.

<img width="1183" height="528" alt="image" src="https://github.com/user-attachments/assets/7900a9bc-963e-4896-a9cd-fee43509074c" />

### The Formatter

The `EmitProgram` method of `Easy6502Formatter` verifies and serializes the code it's given.

It determines the positioning of sections, starting from address `0x600` in the simulator. In the demo, both sections are fixed at their addresses.
However, the formatter is able to dynamically move non-fixed sections while maintaining their file order.

Once the sections are ordered and their virtual addresses are set, the formatter will repeatedly recalculate the entire program until a stable byte representation is reached. If the process exceeds 256 iterations, the formatter quits, to avoid infinite looping.

Finally, patches for each section will be applied to their byte representation, slotting in the values of expression operands and validating that those values are not too big for the chunk layout type.

The result is progressively written to the `Stream` that was passed to the method.
