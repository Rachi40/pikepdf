Title: fix: know the widths of the standard 14 fonts in SimpleFont
Repository: pikepdf/pikepdf, into main
Branch: fix/standard-font-widths

---
A PDF may use the standard 14 fonts without telling their widths (ISO 32000-2, 9.6.2.2), and most forms do that for Helvetica, their usual font. `SimpleFont` then counted every character as zero wide. In a form filled with `ExtendedAppearanceStreamGenerator`:

- a multiline text field was never wrapped, so long text ran out of the right side of the field;
- the characters of a combed field started at the middle of their cells instead of being centered in them.

`tests/resources/form.pdf` shows it. With its field made multiline and 100 pt wide, "The quick brown fox jumps over the lazy dog" was drawn as one line, and now takes three.

`SimpleFont.unscaled_char_width()` now falls back to the known widths of Helvetica, Times and Courier in all their styles, but only if the font has no `/Widths`. It finds the character of a code through the font's `/Encoding`, including `/Differences`. Symbol and ZapfDingbats are left out, since they are not used for text.

The widths are in a new file, `_font_metrics.py`, and were extracted from Adobe's AFM files for the 14 core fonts. For WinAnsiEncoding, all of them agree with the fonts that MuPDF uses in place of the standard ones. Filling every text field of the two other forms in the test resources, whose fields use embedded widths, gives the same bytes as before.

One change in the existing tests: the helper for malformed font dictionaries used the name Helvetica and expected zero widths, so it now uses a name that isn't a standard font.

Assisted by Claude Code
