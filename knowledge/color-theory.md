# Color theory

## Intent

Use color as part of communication, hierarchy and atmosphere. Palette selection is contextual rather than a fixed emotion dictionary.

## Evidence and limits

- Practice [P04] emphasizes the appearance of colors in relation to surrounding colors, not swatches in isolation.
- Research [R09] connects preferences with associations; [R10] reviews color effects and explicitly notes the need for context, moderators and real-world validation.
- Standard [S01] defines contrast requirements for web text and images of text; [S02] addresses meaning conveyed by color alone. The project uses these as accessibility-informed safeguards, not as proof that a raster graphic is fully accessible.

## Select a purposeful palette

1. Identify fixed brand colors, culturally relevant colors and mood requirements. Check their actual significance rather than assuming that a hue has a universal emotional meaning.
2. Choose color roles, not just a set of swatches: base/background, readable foreground, supporting surface or text, and emphasis where needed. A monochrome treatment, a restrained palette or a deliberately multicolor concept may each be appropriate.
3. Use hue, lightness and chroma deliberately. Strong saturation can provide emphasis, but lightness contrast is especially important to legibility. Reserve the strongest contrasts for important elements when possible.
4. Evaluate colors in their actual spatial context and relative area. A small accent behaves differently from a full-canvas field. Inspect color overlap with imagery, texture and gradients.
5. Use complementary, analogous, monochromatic or other relationships as conceptual tools, not formulas for automatic harmony. A deliberate discordant palette can be valid for an expressive event if text remains clear.
6. For brand-constrained graphics, choose approved foreground/background combinations or isolate branding on an appropriate field. Do not recolor a logo to fit a palette without permission.

## Contrast check

For sRGB solid colors, WCAG relative luminance is computed from normalized channels c:

- Linearize each channel: if c <= 0.04045, use c / 12.92; otherwise use ((c + 0.055) / 1.055)^2.4.
- Luminance L = 0.2126 R_linear + 0.7152 G_linear + 0.0722 B_linear.
- Contrast ratio = (L_lighter + 0.05) / (L_darker + 0.05).

Use at least 4.5:1 for essential ordinary text as a conservative project target. The web standard permits 3:1 for qualifying large text, but a large heading in an export may be small on a device: do not infer large-text status from the export's pixel dimensions alone. Prefer a higher margin of contrast for thin strokes, small text and audiences with reduced vision. See [accessibility](accessibility.md).

For gradients, photographs and transparent layers, assess the locally composited background along the text, including the weakest region. A palette-only or average-background calculation is insufficient. If local contrast cannot be measured, use a stable text field and inspect the output; do not claim a measured pass.

## Inspection

- Does the palette reinforce the event, brand and intended mood?
- Is foreground/background contrast sufficient in the actual rendering, including after resizing?
- Is hierarchy still clear in grayscale? If hue carries information, is there also a label, shape or another usable cue?
- Is there any unintentional clash between illustration, text and brand marks?
- Are effects such as neon, gradients, metallic color or glow used for a deliberate purpose rather than as an automatic decorative layer?

Source IDs: [P04, R09, R10, S01, S02](sources.md).
