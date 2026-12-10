# Accessibility and readable communication

## Intent

Ensure the information is usable by as broad an intended audience as possible. Accessibility supports graphic character rather than requiring a uniform aesthetic.

## Evidence and limits

- Research [R01] establishes a relationship between visible character size, viewing conditions and fluent reading. Research [R13], a systematic review of mobile text-size studies for older people, notes a preference for larger text and variation in methods and results.
- Standards [S01] and [S02] concern contrast and non-color cues; [S03] explains text alternatives for images containing text.
- These standards relate to web content, not a certification process for isolated static social graphics. This project applies relevant safeguards without claiming WCAG conformance for a standalone image.

## Requirements and decisions

1. Preserve all essential facts, constraints and access information. Use clear language consistent with the brief and audience. Do not simplify away requirements. Where possible, avoid ambiguous date or time formatting.
2. Set text using actual readable forms, appropriate size and spacing. Ensure the intended display scale, rather than a zoomed editor view, informs decisions. Do not rely on an arbitrary fixed number of pixels across platforms.
3. Target at least 4.5:1 contrast for essential text unless the text is demonstrably large at intended display size and a lower ratio is justified; stronger contrast is preferable for demanding reading conditions. See [color theory](color-theory.md) for calculation and limits. Do not use the logotype exception to downplay necessary organizer identification in accompanying text.
4. Preserve information when color distinctions disappear. Add text labels or another meaningful cue for coded schedules, statuses, locations and legends. Do not rely on an unlabeled red/green distinction.
5. Use clear grouping, distinguishable glyphs and sufficient leading. Avoid text placed directly on unstable or highly detailed backgrounds unless separation has been verified.
6. If the intended audience includes older readers, low-vision readers or people with other reading needs, prioritize generous readable support text, clear digits and high contrast. Do not assume the audience wants a dated visual style or that all individuals have the same needs.
7. A flattened image cannot dynamically reflow text or automatically provide an equivalent to a screen reader. When feasible, provide an accurate textual equivalent of the material information for use as alt text or an accompanying caption, particularly when asked. Do not count information as present on the graphic simply because it might appear in an unpublished caption.
8. Avoid overclaiming: a color-vision simulation or approximate thumbnail inspection is useful but does not replace human accessibility testing.

## Practical checks

| Test | Inspect |
| --- | --- |
| Reduced display | Read exact names, digits, time, location and action without zoom |
| Contrast | Inspect/measure actual foreground and local background, not only named palette colors |
| Grayscale or color-vision simulation | Check important distinctions; add non-color cues if needed |
| Language and glyphs | Check spelling, diacritics, punctuation, ambiguous characters and reading direction |
| Text equivalent | Confirm material facts can be communicated without visual styling |

Record unavailable checks as unverified. If a necessary detail is unreadable, enlarge or recompose it and revise. If all material information cannot fit clearly, explain the conflict and request only the necessary decision on an alternative delivery format.

Source IDs: [R01, R02, R03, R13, S01, S02, S03](sources.md).
