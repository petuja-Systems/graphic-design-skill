# Inspect actual visual artifacts

A review can combine these activities in a single pass or use targeted checks as complexity requires. No specific viewer, OCR tool, renderer or sequence is mandatory. Inspect the final export; preview and source may differ.

## Establish comparison
Identify the actual rendered file and requested target. For refine/adapt, identify the latest approved original and the intended change. Obtain the factual brief and authorized original assets. When the source is unreadable, compare with user-provided transcription or verified public evidence; do not pretend to have read it.

## What to inspect

| View or method | Purpose |
| --- | --- |
| Native/full-size graphic | Spot incorrect glyphs, clipping, unwanted text, asset edges, repeated artifacts, logo distortion, unexpected compression/alpha/orientation and composition details. |
| Representative reduced mobile view | Read all material information without zoom; check first impression, information hierarchy, spacing and type contrast. Use [platform review sizes](../platforms/instagram/mobile-readability.md) for Instagram. |
| Actual platform view or explicitly labeled geometric model | Check crop, overlay, placement, thumbnail recognition and route-specific format. A modeled view is not proof of actual client behavior. |
| Source/brief comparison | Compare each material field (including exact digits, accents, punctuation that changes meaning), restrictions, logos, names and affiliations against correct source. Identify significant missing or added content. |
| Before/after or variant comparison | Check requested delta, unchanged elements, preserved identity, reflow and consistent facts. Pixel differences help exact conversions/edits but are not a quality score for redesign. |
| Targeted measurements | Decode file dimensions/type/size when available; examine local contrast, crop bounds, genuine link or QR destination if material and inspectable. Measure actual data, not intended parameters. |

For a QR code intended to work, decode the final artifact if feasible (also at relevant size); compare destination against the verified brief, inspect quiet zone and placement. Do not follow an unknown destination merely to decode the code, or invent a link. If required but decoding is unavailable, mark the functionality UNVERIFIED; do not assure it works.

## Diagnose communication
Try to read the graphic as its actual intended audience: what is being announced, when/where, what matters and what action is needed? Check if the title or action competes with imagery, sponsor marks, display type or secondary information. Compare the selected concept with the real occasion. Do not demand one focal point when the task legitimately needs multiple equally important items; check whether the intended hierarchy is understandable.

Contrast: check local foreground/background at the actual text area, especially the weakest location on gradients, photos or textures; do not sample only a convenient swatch. Use the existing [contrast guidance](../knowledge/accessibility.md) and any explicit requirement. If measurement is unavailable, record visual contrast observations separately from numeric results. Avoid claiming WCAG conformance for a static graphic. Non-color cues must convey essential coded distinctions.

Inspect imagery for semantic failures, not just artifacts: false landmarks, questionable likeness, invented signs, invented sponsor marks, inappropriate symbolism or documentary-looking fiction. Genuine photographs and intentionally illustrative scenes have different truth constraints. See [imagery knowledge](../knowledge/imagery.md).

## Capabilities and evidence
If actual file access or inspection is unavailable, perform independent checks still possible, then mark the missing checks UNVERIFIED with the actual consequence. Text extraction, OCR, code inspection and metadata may be complementary evidence, never automatic substitutes for inspecting visible text/layout. Do not mistake zoomed-in legibility for reduced-scale legibility. Do not pretend to conduct a user test; if human review is available, record separately.

See [quality gates](gates.md), [evidence and readiness](evidence.md), and [anti-patterns](../anti-patterns/README.md). Evidence basis: [QA01, QA02, QA03, QA04, QA06](sources.md).
