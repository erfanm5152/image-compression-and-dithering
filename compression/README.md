# Image Compression

[The notebook](image-compression.ipynb) follows the discrete cosine transform, quantization, Huffman coding and reconstruction. Its run-length section checks exact recovery of a thresholded input.

| Synthetic color pattern | Reconstructed binary pattern |
| --- | --- |
| ![Generated geometric color test image](examples/color-pattern.png) | ![Binary recovery after run-length decoding](examples/RLE_decoded.png) |

The DCT stage quantizes coefficients before encoding them. Huffman coding recovers the quantized symbols, which the inverse transform uses to reconstruct the image. The notebook reports PSNR and compression ratio.
