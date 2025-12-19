# 6502 Demo Code Explainer

In order to test the framework, a short 6502 demo was written for the Easy6502 emulator.

It displays 32x32 images by copying them from the images section to the emulator's memory-mapped screen area.

The program model is created programmatically through the DemoCLI project, using classes provided by the Demo6502 project

This page describes the test program used for the demo, stepping through the `Demo6502Image` class which creates the model

## Memory Map

### (0x0000 - 0x00FF) Zero Page

The page offset into the images section is stored as a 16-bit value at addresses 0x01-0x02

The mirrored screen map offset is stored as a 16-bit value at address 0x03-0x04

The emulator exposes the ASCII value of the latest keypress at address 0x00FF

### (0x0100 - 0x01FF) Stack

This page is reserved to the 6502's stack, growing from 0x1FF down towards the beginning of memory.

### (0x0200 - 0x05FF) Screen

These four pages exposes the 32x32 (1024) pixel screen, at one pixel per byte.

Note that the emulator uses a fixed 16-colour palette. More information can be found [here](./demo‐utils#easy6502-image-format)

### (0x0600 - 0x0687) `code` section

Contains the assembled code for the demo

### (0x0688 - 0x6a7) Padding

Since the demo outputs a flat file, the area between the `code` and `images` sections is padded with 0x00 (`BRK`)

### (0x06a8 - ) `images` section

Holds raw images in the format of the emulator. The size of the section depends on how many images were assembled into the file, with each image taking 4 pages (1024 bytes).

The images must be in the format the screen expects.

## Sections

Two sections are created, `code` and `images`.

`code` is fixed at address `0x600`, while `images` is fixed at address `0x6a8`

```csharp
//=================//
// DEFINE SECTIONS //
//=================//
Section codeSection = program.CreateOrGetSection("code", "");
codeSection.DesiredAddress = 0x600;
codeSection.IsDesiredAddressFixed = true;

Section imagesSection = program.CreateOrGetSection("images", "");
imagesSection.DesiredAddress = 0x6a8; 
imagesSection.IsDesiredAddressFixed = true;
```

## Image Loading

The demo program automatically searches for `.imgbin` files in the `Images` folder and includes them as fragments.

These images must be in the emulator's format, which is explained in more detail [here](./demo‐utils#easy6502-image-format)

The number of loaded images is stored as an absolute symbol, `NUM_IMAGES`

```csharp
//=============//
// LOAD IMAGES //
//=============//
ulong numImages = 0;
foreach (string imgfile in Directory.GetFiles("Images/"))
{
    if (Path.GetExtension(imgfile).ToLower() != ".imgbin")
        continue;

    // Make one fragment per image
    Fragment imageFragment = imagesSection.CreateFragment();
    Chunk imgChunk = imageFragment.IncBin(imgfile);
    if (imgChunk.CalculateMemSize() != 32 * 32)
        throw new SmlaException($"Loaded image '{Path.GetFileName(imgfile)}' must be {32 * 32} bytes long");

    numImages++;
}

Symbol symAbsNUMIMAGES = program.CreateOrGetSymbol("NUM_IMAGES"); // Number of images
symAbsNUMIMAGES.DefineAsAbsolute(numImages);
```

## Constants
Symbolic constants are declared for use later in the program

```csharp
//===================//
// DECLARE CONSTANTS //
//===================//
// Screen spans addresses 0200-05FF, but it's easier for us to hardcode rather than using a symbol

Symbol symAddrKEYPRESS = program.CreateOrGetSymbol("KEYPRESS");
symAddrKEYPRESS.DefineAsAbsolute(0xFF); // Address of latest keypress

Symbol symAbsNEXT = program.CreateOrGetSymbol("ASCII_NEXT");
symAbsNEXT.DefineAsAbsolute(0x64); // D key

Symbol symAbsPREV = program.CreateOrGetSymbol("ASCII_PREV");
symAbsPREV.DefineAsAbsolute(0x61); // A key

Symbol symAbsSTOP = program.CreateOrGetSymbol("ASCII_STOP");
symAbsSTOP.DefineAsAbsolute(0x73); // S key

// The two following variables in the zero page are used to access screen memory and image memory
// Their upper byte is incremented by 1 every time a page has been written
//  while register Y is used as a byte offset
Symbol symVarIMGADDR = program.CreateOrGetSymbol("IMAGE_ADDRESS");
symVarIMGADDR.DefineAsAbsolute(0x01); // Address of image address variable (since it's 16-bits)

Symbol symVarSCREENADDR = program.CreateOrGetSymbol("SCREEN_ADDRESS");
symVarSCREENADDR.DefineAsAbsolute(0x03); // Address of screen address variable (since it's 16-bits)
```

## Labels and Opcodes
Labels and Opcodes are precalculated and cached in variables in the original code to ease the burden.

```csharp
//======================//
// DECLARE CODE SYMBOLS //
//======================//
Symbol lbl_quit          = program.CreateOrGetSymbol("quit");
Symbol lbl_init          = program.CreateOrGetSymbol("init");
Symbol lbl_loop          = program.CreateOrGetSymbol("loop");
Symbol lbl_clearScreen   = program.CreateOrGetSymbol("clearScreen");
Symbol symSecImages      = program.CreateOrGetSymbol("images"); // Was defined when `images` section was created
Symbol lbl_nextImage     = program.CreateOrGetSymbol("nextImage");
Symbol lbl_prevImage     = program.CreateOrGetSymbol("prevImage");
Symbol lbl_drawImageJump = program.CreateOrGetSymbol("drawImageJump");
Symbol lbl_stopImage     = program.CreateOrGetSymbol("stopImage");
Symbol lbl_drawImage     = program.CreateOrGetSymbol("drawImage");
Symbol lbl_offset        = program.CreateOrGetSymbol("offset");
Symbol lbl_end_offset    = program.CreateOrGetSymbol("end_offset");
Symbol lbl_draw_loop     = program.CreateOrGetSymbol("draw_loop");
Symbol lbl_end_draw      = program.CreateOrGetSymbol("end_draw");
Symbol lbl_clear_loop    = program.CreateOrGetSymbol("clear_loop");
```

Opcode cached is less crucial, so it is left out. The program simply fetches the opcode via the `Mos6502InstructionTable.TryFindOpcode` function

## The Program

First, a single fragment is created in the `code` section, to contain the chunks
```csharp
//===================//
// IMPLEMENT PROGRAM //
//===================//
Fragment codeFragment = codeSection.CreateFragment();
```

### The Main Block
This is the entry point and determines the overall execution of the program

```s
  jsr init         ; Initialise the microprocessor's registers and variables
  jsr drawImage    ; Draw the first image
  jsr loop         ; Loop for user input. When the user quits by pressing S, we return
  jsr clearScreen  ; Clear the screen to black
quit:
  brk              ; Stop the microprocessor
```
```csharp
Mos6502Chunk.CreateAddress(JSR_ABS, SymbolRefExpr.From(program, lbl_init)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateAddress(JSR_ABS, SymbolRefExpr.From(program, lbl_drawImage)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateAddress(JSR_ABS, SymbolRefExpr.From(program, lbl_loop)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateAddress(JSR_ABS, SymbolRefExpr.From(program, lbl_clearScreen)).RegisterToFragment(codeFragment);

lbl_quit.DefineAsLabel(
    Mos6502Chunk.CreateImplied(BRK_IMPL).RegisterToFragment(codeFragment),
    0);
```

We observe the first expressions, being symbol references, and the first label definition, attaching to the `quit: brk` chunk

### The Initialisation Subroutine
```s
init:
  lda #NUM_IMAGES            ; If there are no loaded images, we quit immediately
  cmp #0
  beq quit
  ldy #0                     ; Set current image to 0. Y tracks current image
  sty KEYPRESS               ; Reset keypress just in case
  sty SCREEN_ADDRESS         ; Lower byte of screen address won't change, it's always 0, so pre-store
  lda #<$ images & 0xFF $>   ; Lower byte of image address won't change since images are 0x400 bytes long, so pre-store
  sta IMAGE_ADDRESS
  rts
```
```csharp
lbl_init.DefineAsLabel(
    Mos6502Chunk.CreateImmediate(LDA_IMM, SymbolRefExpr.From(program, symAbsNUMIMAGES)).RegisterToFragment(codeFragment),
    0);

Mos6502Chunk.CreateImmediate(CMP_IMM, LiteralExpr<ulong>.FromValue(program, 0)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateRelative(BEQ_REL, SymbolRefExpr.From(program, lbl_quit)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateImmediate(LDY_IMM, LiteralExpr<ulong>.FromValue(program, 0)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateImmediate(STY_ZPG, SymbolRefExpr.From(program, symAddrKEYPRESS)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateImmediate(STY_ZPG, SymbolRefExpr.From(program, symVarSCREENADDR)).RegisterToFragment(codeFragment);

var images_lower = BinaryExpr<ulong, ulong, ulong>.From(
    program,
    SymbolRefExpr.From(program, symSecImages),
    LiteralExpr<ulong>.FromValue(program, 0xFF),
    SymbolMath.BitwiseAnd
);
Mos6502Chunk.CreateImmediate(LDA_IMM, images_lower).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateImmediate(STA_ZPG, SymbolRefExpr.From(program, symVarIMGADDR)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateImplied(RTS_IMPL).RegisterToFragment(codeFragment);
```

We see the appearance of the first binary expression.

Here we bitwise-and the `images` section's address with 0xFF, keeping the lower byte.

Since images are aligned on pages (0x400 bytes) all images will start at the same offset into a page.\
In this case, it is 0xA8, since the `images` section begins at 0x06A8

### User Input Selection

In this section we see conditional branching based on the user's input.

A and D will select the previous and next image, while S will exit the loop.

```s
loop:
  lda KEYPRESS       ; Read the latest key and check if it matches a command
  cmp #ASCII_NEXT
  beq nextImage
  cmp #ASCII_PREV
  beq prevImage
  cmp #ASCII_STOP
  beq stopImage
  jmp loop           ; Loop until we get a valid key

nextImage:			 ; If user presses D, increment the image counter and wrap around if needed
  iny
  cpy #NUM_IMAGES    ; Wrap around to zero if greater than or equal to NUM_IMAGES
  bmi drawImageJump
  ldy #0
  beq drawImageJump  ; Unconditional branch

prevImage:                ; Ditto for A, but decrement the image counter
  dey
  bpl drawImageJump       ; Wrap around to NUM_IMAGES if less than 0
  ldy <$ #NUM_IMAGES-1 $>
 
drawImageJump:
  jsr drawImage
  jmp loop

stopImage:
  rts                ; Exit to clearScreen
```
```csharp
/* LOOP */
lbl_loop.DefineAsLabel(
    Mos6502Chunk.CreateImmediate(LDA_ZPG, SymbolRefExpr.From(program, symAddrKEYPRESS)).RegisterToFragment(codeFragment),
    0);

Mos6502Chunk.CreateImmediate(CMP_IMM, SymbolRefExpr.From(program, symAbsNEXT)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateRelative(BEQ_REL, SymbolRefExpr.From(program, lbl_nextImage)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateImmediate(CMP_IMM, SymbolRefExpr.From(program, symAbsPREV)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateRelative(BEQ_REL, SymbolRefExpr.From(program, lbl_prevImage)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateImmediate(CMP_IMM, SymbolRefExpr.From(program, symAbsSTOP)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateRelative(BEQ_REL, SymbolRefExpr.From(program, lbl_stopImage)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateAddress(JMP_ABS, SymbolRefExpr.From(program, lbl_loop)).RegisterToFragment(codeFragment);


/* NEXTIMAGE */
lbl_nextImage.DefineAsLabel(
    Mos6502Chunk.CreateImplied(INY_IMPL).RegisterToFragment(codeFragment),
    0);
Mos6502Chunk.CreateImmediate(CPY_IMM, SymbolRefExpr.From(program, symAbsNUMIMAGES)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateRelative(BMI_REL, SymbolRefExpr.From(program, lbl_drawImageJump)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateImmediate(LDY_IMM, LiteralExpr<ulong>.FromValue(program, 0)).RegisterToFragment(codeFragment);
Mos6502Chunk.CreateRelative(BEQ_REL, SymbolRefExpr.From(program, lbl_drawImageJump)).RegisterToFragment(codeFragment);


/* PREVIMAGE */
lbl_prevImage.DefineAsLabel(
    Mos6502Chunk.CreateImplied(DEY_IMPL).RegisterToFragment(codeFragment),
    0);
Mos6502Chunk.CreateRelative(BPL_REL, SymbolRefExpr.From(program, lbl_drawImage)).RegisterToFragment(codeFragment);
var numimgm1_expr = BinaryExpr<ulong, ulong, ulong>.From(
    program,
    SymbolRefExpr.From(program, symAbsNUMIMAGES),
    LiteralExpr<ulong>.FromValue(program, 1),
    SymbolMath.Sub
);
Mos6502Chunk.CreateImmediate(LDY_IMM, numimgm1_expr).RegisterToFragment(codeFragment);


/* DRAWIMAGEJUMP */
lbl_drawImageJump.DefineAsLabel(
    Mos6502Chunk.CreateAddress(JSR_ABS, SymbolRefExpr.From(program, lbl_drawImage)).RegisterToFragment(codeFragment),
    0);
Mos6502Chunk.CreateAddress(JMP_ABS, SymbolRefExpr.From(program, lbl_loop)).RegisterToFragment(codeFragment);


/* STOPIMAGE */
lbl_stopImage.DefineAsLabel(
    Mos6502Chunk.CreateImplied(RTS_IMPL).RegisterToFragment(codeFragment),
    0);
```

### Image Drawing Routine

This is the core of the program. The drawing routine expects register Y to contain the ID of the image

The value of Y is saved to stack since the register will be reused for indirect addressing, and it is restored after the image has been drawn.

Note that the `KEYPRESS` variable in memory is reset to 0 so that the next loop won't immediately change and redraw a new image.

#### Indexing the Image and Screen Memory
The 6502's registers can only hold 8-bit (256) values, but images span four pages (1024 bytes).

To solve this problem, the Y register is used as an offset into a page which is added to either IMAGE_ADDRESS or SCREEN_ADDRESS using
indirect addressing. When Y rolls over, the address in memory is increased by one page.

#### Drawing an Image
When called, `drawImage` will reset `SCREEN_ADDRESS` to `0x0200` (by resetting its upper byte to 2) and reset `IMAGE_ADDRESS` to the beginning of the `images` section.

Then, the value in `Y` is decremented until it reaches 0, adding 4 to the page number of `IMAGE_ADDRESS`. The final result will be the start address of the image to draw.

Register A is used to copy the pixel data from the image to the screen\
Register Y is incremented and used as an index into the current page of both the screen and image data\
Register X keeps track of the number of pages to write, decrementing every time Y rolls over until reaching 0


```s
drawImage:
  tya                        ; Save current image (Y) to stack
  pha                        ;
  lda #0		     ; Set keypress to 0 to avoid flashing
  sta KEYPRESS
  lda #2                     ; Reset the screen address, it's always 2
  sta <$ SCREEN_ADDRESS+1 $>
  lda #<$ images >> 8 $>     ; Reset the image address. Get upper byte of images section into A
  cpy #0                     ; Address of image is 0x400*Y + (IMAGE_ADDRESS), so we count down, adding 4 to A
  beq end_offset
offset:
  clc
  adc #4
  dey
  bne offset
end_offset:
  sta <$ IMAGE_ADDRESS+1 $>  ; Store the upper byte now that it points to the correct image
  ldx #4                     ; Now we need to copy the 4 pages per image, using X to track
  ldy #0                     ; And we use Y as the index into the page
draw_loop:
  lda (IMAGE_ADDRESS),Y      ; Load from image through Y-offset indirection
  sta (SCREEN_ADDRESS),Y     ; Store to screen space through same Y-offset indirection
  iny                        ; Increment Y.
  bne draw_loop              ; If it didn't roll over to 0, continue on same page
  inc <$ IMAGE_ADDRESS+1 $>  ; Otherwise, increase page for address variables and decrease X
  inc <$ SCREEN_ADDRESS+1 $>
  dex
  bne draw_loop              ; If X hasn't reached 0, we still have more pages to draw
end_draw:
  pla                        ; Pull current image back from stack into Y
  tay
  jmp loop
```

Since this code does not introduce new features and is lengthy, its C# version is not included.

### Screen Clearing

When the user presses S, the program quits, but it clears it screen first.

The process for this is very similar to drawing an image, except it simply writes zeroes to the screen memory area.

```s
clearScreen:
  lda #2                     ; Reset screen address to 0200
  sta <$ SCREEN_ADDRESS+1 $>
  lda #0                     ; Just iterate over screen space, writing 0
  ldx #4
  ldy #0
clear_loop:
  sta (SCREEN_ADDRESS),Y
  iny
  bne clear_loop
  inc <$ SCREEN_ADDRESS+1 $>
  dex
  bne clear_loop
  rts
```