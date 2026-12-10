# Mobile readability

## Evidence

- [MR01] studies how visible print size and display dimensions jointly constrain continuous reading. The necessary balance changes with display format and visual acuity; its numerical results are not universal raster poster type sizes.
- [MR02] investigates age, displayed character size and exposure time on mobile devices. Different viewing needs motivate testing observable legibility rather than setting a fixed viewing duration.
- [MR03] compares attention to newsfeed elements on desktop, mobile and in different environments. It is not an Instagram event-poster study and does not prove that more attention means comprehension.
- [MR04] studies attention to political Instagram posts; its task and outcomes do not justify general claims about event poster performance.
- See M2 [accessibility](../../knowledge/accessibility.md), [typography](../../knowledge/typography.md) and the [research register](../../knowledge/sources.md), especially R01 and R13, for print-size evidence, older-reader needs and accessibility safeguards.

## Reproducible review sizes

For a 1080-pixel-wide export, render or downsample a review copy without stretching:

| Preview width | Scale | Purpose |
| --- | --- | --- |
| 390 px | 36.1% | Representative full-width mobile review |
| 360 px | 33.3% | Primary project mobile review |
| 320 px | 29.6% | Narrow or demanding viewing stress test |
| 120 px (after 3:4 thumbnail crop) | Depends on crop | Profile-grid recognition only |

These are deliberately chosen project test widths in logical image/display units, not official Instagram viewport sizes or physical screen pixel densities. Use the actual available viewport if more representative, and record the scale. Avoid pretending that a browser zoom or a device's physical pixels correspond to visual angle without measurements.

For a 1080-wide asset, a source glyph height h scales to h × w/1080 at review width w. Example: an actual glyph height of 36 export pixels becomes approximately 12 pixels at 360 width. Nominal font size is not glyph height; x-height, stroke weight, glyph shapes, contrast and rendering affect legibility. This example is arithmetic, not a minimum or a pass threshold.

## Review process

1. Open the actual final export at native size; compare all visible text, numbers, marks and details to the factual brief.
2. Inspect the 360-wide rendition, then 320 and/or 390 to stress-test when tools permit. No zoom while judging representative viewing size. Read every material detail that the graphic is intended to convey, including venue, date, time, contact and price.
3. Identify the main message through a quick-glance review. Use a brief qualitative check, not an invented seconds-to-understand requirement. Pay attention to whether imagery competes with the information.
4. Check local text/background contrast using [color theory](../../knowledge/color-theory.md), especially gradients, textures and photos. Target at least 4.5:1 for ordinary essential text; prefer stronger contrast and more robust glyphs for demanding audiences. Do not infer WCAG large-text status from nominal export size.
5. Look for letters and digits that merge, faint thin strokes, tightly tracked text, oversmoothing, compression artifacts, broken diacritics and confusing line breaks. Review color-dependent distinctions with a non-color cue.
6. For dense layouts, improve grouping, line breaks, available text space and type size before removing information. For an older audience, prefer generous legible hierarchy without assuming a single aesthetic preference.
7. In a separate profile thumbnail check, recognize the main message or identity; do not judge full detail readability from a 120 px thumbnail. In stories, additionally check the unobstructed content region.
8. For public communication, supply accurate short alt-text or a textual equivalent as useful/asked, especially when complex text is embedded. The text must preserve material facts and should not rely on a guessed meaning.

If an actual device review or reader test is possible, record it separately. A model's visual review is not an empirical human study. Mark unavailable checks as UNVERIFIED; do not claim a quantified reading speed, universal accessibility or an engagement improvement based on a thumbnail simulation.
