# Quality assurance

Evaluate the **actual final artifact**, not the prompt, source markup, plan, renderer's success message or the agent's confidence. The purpose is to deliver reliable, contextually appropriate design, not to enforce a universal aesthetic.

## Use proportionately

1. Apply the relevant [general gates](gates.md) plus the selected [platform profile](../platforms/README.md). For Instagram use its [placement and export gates](../platforms/instagram/quality-gates.md).
2. Inspect actual output with the [inspection guide](inspection.md). Evaluate scope, facts, logos, rights, format, mobile readability and communication before decorative preference. Several gates can be checked in one inspection.
3. Diagnose concrete issues using the [anti-pattern catalog](../anti-patterns/README.md). Classify severity and distinguish a problem from an intentional, effective stylistic choice. For deeper comparisons use the [optional anchored rubric](rubric.md).
4. Fix and recheck relevant defects according to [revision](revision.md), record evidence proportionately, and decide readiness using the [evidence/status model](evidence.md).

A straightforward edit may need a single compact review of the final result and its changed facts. A more complex graphic or set of variants may need targeted measurements, source comparison and multiple revisions. Do not require an elaborate report, fixed number of versions, numeric score or additional exploration on every task.

## Status at a glance

| Gate status | Meaning |
| --- | --- |
| PASS | Applicable criterion checked with adequate evidence and satisfied |
| FAIL | Applicable criterion checked and not satisfied |
| UNVERIFIED | Applicable criterion cannot be established from available evidence |
| NOT_APPLICABLE | Criterion genuinely outside this brief, output or placement; give a reason |

Severity describes the consequence of a failure, not a style category: critical (accuracy, required constraints, essential access or trust), material (communication/design problem affecting fitness), minor (limited refinement), or preference (no demonstrated problem; not a failed gate).

A critical FAIL or critical UNVERIFIED, or an unresolved material defect, prevents a fully publication-ready claim. Optional unverified checks and minor issues are not automatic blockers; disclose material limitations. A missing raster or image is not a finished graphic. Do not average away a hard failure, treat unavailable checks as passes or equate a successful model preview with live-platform verification.

See [evidence and readiness](evidence.md) for precise rules; [illustrative QA cases](cases.md) for edge cases; [source register](sources.md) for research and limitations. Actual rendered evaluation, baseline comparison and reviewer calibration remain M7.
