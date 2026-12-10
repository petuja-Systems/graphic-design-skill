# Typography and accessibility

Check only relevant patterns and actual consequences. The possible cause is a hypothesis; verify it with available evidence. No pattern is an automatic ban.

## AP06 — Illegible supporting details

- **Observed problem:** Date, venue, terms or contact details cannot be read at relevant display size.
- **Diagnose:** Text may be too small, thin, crowded or low-contrast; test actual reduced raster and distinguish font size from glyph height.
- **Correct:** Increase usable text space, strengthen type, reflow content, improve local contrast; do not omit material details.
- **Valid exception:** Small secondary annotation can be legitimate if not essential and still appropriate to scope.
- **Gates:** Q05 (severity depends on consequence).

## AP07 — Incoherent type relationships

- **Observed problem:** Unmotivated type changes or inconsistent labels obscure relative roles.
- **Diagnose:** Type scale, weight, tracking or family choices conflict rather than form a purposeful vocabulary.
- **Correct:** Assign roles; unify repeated roles, allow intentional expressive accents; align spacing and scale.
- **Valid exception:** Mixed typefaces, contrasting letterforms or custom display lettering can work without a fixed font count.
- **Gates:** Q06/Q07 (severity depends on consequence).

## AP08 — Broken or ambiguous glyphs

- **Observed problem:** Missing accents, extra letters, merged digits, placeholder boxes or misleading line breaks change text or comprehension.
- **Diagnose:** Check Unicode, actual font/shaping, OCR only as complement, visual source comparison.
- **Correct:** Correct text, use suitable fonts/shaping or exact composition, re-export and inspect actual glyphs.
- **Valid exception:** Intentional lettering deformation is fine if meaning remains reliably recoverable.
- **Gates:** Q02/Q05/Q09 (severity depends on consequence).

## AP09 — Weak contrast on changing background

- **Observed problem:** Some words disappear against parts of a photo, gradient or texture even when palette swatches appear contrasting.
- **Diagnose:** Inspect worst relevant local foreground/background at actual size, measure where feasible.
- **Correct:** Reposition, adjust local luminance or use deliberate background separation; retain character without mandatory opaque panels.
- **Valid exception:** Gradients/photos are reasonable if local contrast and legibility hold.
- **Gates:** Q05/Q09 (severity depends on consequence).

## AP10 — Color-only meaning

- **Observed problem:** Important status, schedule or eligibility differences depend solely on red/green or another hue distinction.
- **Diagnose:** Check whether the meaning survives a non-color reading; simulate if useful, not as human proof.
- **Correct:** Add text, shape, position, pattern or labels carrying the same distinction.
- **Valid exception:** Decorative color differences need not encode information.
- **Gates:** Q05 (severity depends on consequence).

See [gate definitions](../quality/gates.md), [revision policy](../quality/revision.md), [design foundations](../knowledge/README.md) and [evidence register](../quality/sources.md).
