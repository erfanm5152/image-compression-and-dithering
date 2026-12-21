# Dithering

Run [the notebook](dithering.ipynb) to compare ordered thresholds and Floyd–Steinberg error diffusion.

| Grayscale input | Floyd–Steinberg | Ordered |
| --- | --- | --- |
| ![Grayscale geometric pattern](examples/grayscale.png) | ![Black and white error diffusion](examples/FS-dithered.png) | ![Regular black and white pattern](examples/o_dithered.png) |

The ordered method compares each pixel against a repeating 4×4 threshold matrix. Error diffusion rounds a pixel and passes the error to its neighbors using weights 7/16, 3/16, 5/16 and 1/16.
