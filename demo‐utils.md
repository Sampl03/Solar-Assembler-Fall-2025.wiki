# Python Utilities for Demo

The [`Easy6502` emulator](https://skilldrick.github.io/easy6502/simulator.html) does not allow loading binary files directly and has a special image format with a custom palette.

To bridge the gap between the framework demo and the emulator, two small Python scripts were written.

## BinToDCB
*Source: [bintodcb.py](https://github.com/Sampl03/Solar-Assembler-Fall-2025/blob/main/BinToDCB/bintodcb.py)*

While loading binaries is not possible with the `Easy6502` emulator, it does allow defining arbitrary bytes through the `DCB` directive which will be interpreted properly by the emulator.

BinToDCB (`bintodcb.py`) takes advantage of this features, and is a simple script that simply transforms a binary file into the corresponding `DCB` calls.

The assembled image must be named `demo6502_image.o` and be placed in the same folder as the script.\
Once run, the program will output `demo6502_image.s`, the contents of which can be pasted into the emulator and run.

```py
with open("demo6502_image.o", "rb") as fin:
    with open("demo6502_image.s", "w") as fout:
        while (len(line := fin.read(16)) > 0):
            fout.write("DCB ")
            line = [f"${byte:02X}" for byte in line]
            fout.write(", ".join(line) + "\n")
```

## ImagePrep
*Source: [quantize.py](https://github.com/Sampl03/Solar-Assembler-Fall-2025/blob/main/ImagePrep/quantize.py)*

The emulator uses a 16-colour palette described below, which is provided as the `palette.bmp` file

ImagePrep (`quantize.py`) takes image files in the `in` folder, resizes them and quantizes the colours to the palette, and outputs the converted images in the `out` folder as pairs of a Bitmap image (`.bmp`) and an emulator-compatible binary dump (`.imgbin`)

Note that all images are resized to 32x32 pixels, which may cause squashing or stretching for non-square pictures, as well as pixelization.\
Colour accuracy is also likely to not be great due to the limited palette.

The `.imgbin` files can be pasted into the `Images` folder of the DemoCLI project to add them to the project

The script depends on [`numpy`](https://pypi.org/project/numpy/) and [`PIL`](https://pypi.org/project/pillow/)

```py
import pathlib
import numpy as np
from PIL import Image

palette = np.array(Image.open("palette.bmp")).reshape(-1).tolist()
palette_img = Image.new('P', (1, 1))
palette_img.putpalette(palette)

in_dir = pathlib.Path('in')
out_dir = pathlib.Path('out')

for imgfile in in_dir.iterdir():
    if not imgfile.is_file():
        continue

    img_name = imgfile.stem

    image = Image.open(imgfile)\
                 .convert('RGB')\
                 .resize((32, 32), Image.Resampling.NEAREST)
    image = image.quantize(
                 palette = palette_img,
                 method = Image.Quantize.MEDIANCUT,
                 dither=Image.Dither.NONE)

    image.save(out_dir / f"{img_name}.bmp")

    with open(out_dir / f"{img_name}.imgbin", "wb") as binfile:
        array = np.array(image).reshape(-1)
        binfile.write(bytearray(array))
```

### Easy6502 Image Format

An image is 32x32 pixels with one byte per pixel, or 1024 bytes, in row-major order.

The lower 4 bits of a byte represents an index into this palette (left-to-right, top-to-bottom):\
<img width="129" height="130" alt="image" src="https://github.com/user-attachments/assets/231b5bbc-0da5-4134-8068-4498f0aa260b" />

### Image Comparisons
Comparison of the inputted images and their outputted versions

| Original | Converted |
|---|---|
| <img width="100" alt="canada.png" src="https://github.com/Sampl03/Solar-Assembler-Fall-2025/blob/main/ImagePrep/in/canada.png" /> | <img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/19581721-5a74-4e3f-a151-bb73c245be64" /> |
| <img width="100" alt="lis.png" src="https://github.com/Sampl03/Solar-Assembler-Fall-2025/blob/main/ImagePrep/in/lis.png" /> | <img width="100" alt="image" src="https://github.com/user-attachments/assets/a78f883e-9763-40c8-91e9-66f2bcc6dadc" /> |
| <img width="100" alt="trilium.jpg" src="https://github.com/Sampl03/Solar-Assembler-Fall-2025/blob/main/ImagePrep/in/trilium.jpg" /> | <img width="100" alt="image" src="https://github.com/user-attachments/assets/e9f1900e-2a9e-456d-9b7e-48f389c08136" /> |
| <img width="100" alt="uottawa.png" src="https://github.com/Sampl03/Solar-Assembler-Fall-2025/blob/main/ImagePrep/in/uottawa.png" /> | <img width="100" alt="image" src="https://github.com/user-attachments/assets/72898ab5-16f5-43dd-ab33-cd5cd9159494" /> |

[Image Credits](https://github.com/Sampl03/Solar-Assembler-Fall-2025/blob/main/ImagePrep/image_credits.md)