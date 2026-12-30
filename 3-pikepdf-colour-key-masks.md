Title: feat: apply colour-key masks to indexed, low-bit and JPEG images
Repository: pikepdf/pikepdf, into main
Branch: feat/colorkey-mask-indexed

---
Many programs store a GIF or PNG that has a transparent palette colour as an indexed image with a colour-key mask, for example `/Mask [3 3]` (ISO 32000-2, 8.9.6.4). `PdfImage.as_pil_image()` and `extract_to()` did not apply it: they warned and returned an opaque image, so a logo came out with a solid background.

A JPEG with a colour-key mask was worse. Extracting it raised `PdfError: read_bytes called on unfilterable stream`.

The mask is now applied to:

- indexed images with 1, 2, 4 or 8 bits per component, where the range is of palette indices;
- grayscale images with 1, 2 or 4 bits per component, including CCITT and JBIG2 images;
- JPEG and JPEG 2000 images in grayscale, RGB or CMYK. Their samples come from Pillow, since qpdf does not decode them.

The range is compared with the stored samples, before `/Decode` is applied, as the standard says. 16-bit images are still returned opaque with a warning.

I compared the alpha channel with MuPDF's for each of these bit depths with Flate data, for gray images and for palettes of gray, RGB and CMYK colours, with and without a reversed `/Decode`. All of them agree.

Assisted by Claude Code
