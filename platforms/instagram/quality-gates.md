# Instagram quality gates

Use these in addition to the [general gates](../../quality/gates.md); share evidence where checks overlap. Evaluate the final exported file, not its prompt or the internal design plan. Status values: PASS, FAIL, UNVERIFIED; use NOT_APPLICABLE only for gates outside the requested placement or delivery route.

| ID | Gate | Check and required evidence | Failure action |
| --- | --- | --- | --- |
| IG-G01 | Output profile | Actual placement, target dimensions and decoded raster dimensions match `formats.yaml` or the explicit supported profile | Re-render or recompose, never stretch |
| IG-G02 | Route compatibility | For explicit API-ready outputs: actual JPEG, byte size at or below conservative target, sRGB when measurable, documented feed ratio interval or recommended story ratio. For unspecified routes check normal project export; do not claim API acceptance | Convert deliberately and re-inspect, adapt ratio or flag conflict |
| IG-G03 | Content and editorial integrity | Compare actual visible text, numbers, spelling, dates, places, contacts, conditions and marks to verified brief; distinguish critical uncertainty | Fix precise typesetting/asset; resolve or disclose critical discrepancy |
| IG-G04 | Mobile readability | Inspect actual 360-wide preview (or a representative real view); where feasible also 320/390. Material facts decipherable without zoom; adequate contrast and meaningful grouping | Enlarge, simplify competing visual detail, reflow, review again |
| IG-G05 | Feed preview | For feed, inspect full feed rendering and centered 3:4 crop model, optionally actual preview. Main message/identity reasonably recognizable; avoid clipping critical focal content | Reposition/recompose; record actual preview/model distinction |
| IG-G06 | Story overlays | For story, inspect critical text/marks against the organic planning region or actual target preview; account for requested sticker area | Move or restructure content; never bake in fake interaction |
| IG-G07 | Multi-output consistency | For feed + story or carousel: independently validate each export; same verified facts and brand, coherent art direction; identical selected carousel dimensions and correct order, or separate feed/story compositions | Recompose or reorder as required |
| IG-G08 | Export fidelity | Final visual inspection at native size including image quality, contrast, clipping, orientation, authentic logos, readable glyphs and unwanted artifacts. File type and color properties verified where tools permit | Fix visual/render/export problem, inspect final result again |
| IG-G09 | Accessible equivalent | If requested, accurate material content in readable text/alt text; non-color cues where meaningful; no claim of standalone-image WCAG conformance | Correct or supply equivalent text, improve graphic cues |
| IG-G10 | Final revision | Review concrete issues, revise and re-check affected gates. Keep test overlays and thumbnails out of deliverables | Repeat until material defects are corrected or explicitly disclosed |

## Evidence model

Account for each applicable gate with proportionate internal evidence: target, status, evidence/measurement and any relevant defect, correction and re-check outcome. Follow the [shared evidence/status model](../../quality/evidence.md) and distinguish critical/material subchecks from minor/optional ones. Evidence may include measured file dimensions, byte size, preview scale, crop rectangle, visual review notes or current documented route constraints. Keep records concise unless the user requests detail.

A simulated preview can PASS a **model check** but does not guarantee a live-client crop or UI overlay placement. If an actual view is required and unavailable, mark that separate live check UNVERIFIED. The native app and API are not interchangeable. Do not infer actual file size, decoded dimensions, color profile or legibility from a generation prompt.

Factual integrity, requested format, required branding and essential readability are critical. An unresolved critical or material defect or unavailable critical/material check must be clearly disclosed; do not call the graphic fully publication-ready. For unverified optional aspects, explain the limitation without unnecessarily blocking normal design work. Do not publish solely for verification.

See [verification](verification.md) for deterministic profile-level test cases. Cross-agent and real-world visual benchmarks remain for M7.
