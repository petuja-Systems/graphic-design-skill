# Rendering and placement

Check only relevant patterns and actual consequences. The possible cause is a hypothesis; verify it with available evidence. No pattern is an automatic ban.

## AP21 — Visible rendering defects

- **Observed problem:** Malformed shapes, duplicated parts, unwanted text, artifacts, compression or poor edges affect output.
- **Diagnose:** Inspect native raster and compare visual intent/authorized source; distinguish intentional mark-making.
- **Correct:** Fix local defect, replace asset, re-render or switch production route; inspect final export.
- **Valid exception:** Artistic grain, collage seams and deliberate rough marks can be intentional.
- **Gates:** Q09 (severity depends on consequence).

## AP22 — Stretching or careless crop

- **Observed problem:** Aspect ratio changed through distortion or crop removes required text or focal content.
- **Diagnose:** Measure actual dimensions and inspect target view; check original asset proportions.
- **Correct:** Recompose, recrop only where safe or use appropriate native source; verify target profile.
- **Valid exception:** Intentional artistic distortion is acceptable if no required mark/fact/asset integrity is violated.
- **Gates:** Q03/Q04/Q05/Q09 (severity depends on consequence).

## AP23 — Overlay/thumbnail conflict

- **Observed problem:** Essential story text is in overlay risk region or grid crop hides primary identity.
- **Diagnose:** Inspect actual or modeled placement and distinguish model from live client.
- **Correct:** Reposition or reflow critical elements and review target, not merely shrink everything.
- **Valid exception:** Decorative imagery may extend beyond safe area; full detail need not be legible in profile thumbnail.
- **Gates:** Q04/Q05/Q10 (severity depends on consequence).

## AP24 — Export mismatch

- **Observed problem:** File named PNG/JPEG has wrong decoded format, dimensions, orientation, transparency or route constraints.
- **Diagnose:** Verify actual file properties and final visual export; filename alone is not evidence.
- **Correct:** Export correct profile, flatten/orient as needed, inspect converted file.
- **Valid exception:** A clearly labeled editable source or alternate file can be useful but not a substitute for required export.
- **Gates:** Q04/Q09 (severity depends on consequence).

## AP25 — Variant drift

- **Observed problem:** Feed, story or slides alter facts, marks, narrative order or lose recognizable shared identity.
- **Diagnose:** Compare actual variants to brief and one another; check each target independently.
- **Correct:** Recompose independently with shared concept and facts; reorder or correct individual variant.
- **Valid exception:** Different layout per format is desirable when identity stays coherent.
- **Gates:** Q02/Q10 (severity depends on consequence).

See [gate definitions](../quality/gates.md), [revision policy](../quality/revision.md), [design foundations](../knowledge/README.md) and [evidence register](../quality/sources.md).
