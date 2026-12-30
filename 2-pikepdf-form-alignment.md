Title: feat: respect alignment and auto-size text in filled form fields
Repository: pikepdf/pikepdf, into main
Branch: feat/form-text-alignment

---
#685 reported that generated appearance streams ignore the alignment of a text field. That is a limitation of qpdf, but `ExtendedAppearanceStreamGenerator` exists to go beyond it, and its documentation listed "Quadding is still ignored". So an amount in a right-aligned field, or a name in a centered one, was drawn at the left edge.

`ExtendedAppearanceStreamGenerator` now handles, for text fields and combo boxes:

- **Alignment** (`/Q`): in single-line, multiline and combed fields. In a combed field, the text moves by whole cells.
- **Auto-sized text** (a font size of zero in the `/DA`, 12.7.4.3): it was always drawn at 11 pt, so it overflowed small fields. A single line now gets the largest size that fits the height and width of the field. Multiline text starts at 11 pt and shrinks until it fits, and combed text fits its cells. It never gets smaller than 4 pt.

For single-line fields, qpdf still generates the appearance, and only the position and the font size of its text are changed. Borders, backgrounds and a rotated `/Matrix` are kept.

What stays the same:

- Left-aligned text with a fixed size gives the same bytes as before, in all three kinds of fields.
- If the widths of the font are not known, single-line text stays as qpdf draws it, and multiline text stays at the left. That is still the case for Helvetica without `/Widths`; my pull request about the widths of the standard 14 fonts covers it. The two don't depend on each other.
- If the `/DA` sets a text matrix, alignment is not applied.

I compared the result with the old one on 4,500 generated fields with odd values, fonts, `/DA` strings and boxes. No field that could be filled before raises now, and only aligned or auto-sized fields differ.

Assisted by Claude Code
