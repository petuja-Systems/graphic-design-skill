# Evidence, severity and readiness

## Gate statuses

PASS requires a real observation or measurement appropriate to the criterion, not a promised future check. FAIL requires a concrete mismatch. UNVERIFIED means evidence is insufficient, including unavailable image inspection, missing source assets, unknown routes, unmeasured file properties or unreadable source text. NOT_APPLICABLE requires an actual reason why the criterion does not apply; unavailable tools are not a reason for NOT_APPLICABLE.

Record status at subcheck level when needed (for instance text transcription PASS, date conflict UNVERIFIED, optional external verification not applicable to a fictional event). For summarizing a gate: FAIL if any applicable subcheck FAILs; otherwise UNVERIFIED if any applicable subcheck is UNVERIFIED; otherwise PASS when at least one subcheck applies, NOT_APPLICABLE only if none applies. Preserve subcheck severity for readiness; a minor FAIL plus critical UNVERIFIED still blocks readiness. Do not assume a gate summary alone establishes severity.

## Severity and decision

For a failed check or unresolved uncertainty, consider what the recipient would misunderstand, be unable to do or incorrectly trust. The consequence is contextual, not the number of visual flaws. Critical status is required for explicit hard constraints, material factual/identity integrity, essential readability, required output/rights and critical checks. Contextual design criteria become critical if they compromise these requirements. See [rubric](rubric.md).

Evaluate each requested artifact, and cross-artifact requirements when relevant:

| Readiness | Decision rule |
| --- | --- |
| READY | The requested actual artifact exists, required critical checks PASS (or truly NOT_APPLICABLE), material applicable checks PASS or are resolved, and only minor/optional limitations remain. Disclose them if relevant. This is project readiness, not proof of actual future upload or universal accessibility. |
| REVIEW_REQUIRED | Any applicable critical or material check FAILs or is UNVERIFIED, critical input remains disputed, or requested constraints cannot be met. Try to fix; if blocked, provide useful draft work labeled with the limitation, not a ready graphic. |
| PARTIAL | Multiple requested outputs: some are READY, others REVIEW_REQUIRED or unavailable. Identify each separately; do not claim the entire set is ready. A shared critical conflict or required cross-output inconsistency prevents claiming the affected files ready for that intended set. |
| NOT_PRODUCED | The requested graphic cannot be created/delivered by available capabilities. Provide useful alternate artifact or brief with explicit distinction; do not label it as the finished requested file. |

A noncritical check may be optional only if the task and platform requirements actually permit it (e.g. live device testing not requested, modeled crop checked). An optional observation may remain UNVERIFIED without blocking; an unavailable essential visual review cannot. If an issue is substantial enough to make the output unfit, classify material or critical instead of optional. Do not downgrade to reach READY.

## Evidence types

- Actual decoded file measurement: dimensions, format, byte count; metadata when relevant and inspectable.
- Actual visual inspection: artifact identifier, full/reduced display view, observed text, visual defects and concrete comparisons.
- Reference/source comparison: supplied fact/asset, authorized current source, verified edition/claim; do not confuse source text with observed output.
- Modeled preview/analysis: crop dimensions, contrast sample, color simulation; record assumptions, distinguish from actual client or human reader.
- Human review (if actually obtained): reviewer role and task, observations; subjective ratings are not objective proof.

A generation prompt, file basename, code string, intended dimensions or a tool success message alone is not adequate evidence. OCR can support checking spelling but can misread glyphs and miss clipping, contrast or semantic errors. Do not claim measurements, QR decoding, pixel diffs or human reviews not performed.

## Optional compact record

Use a few internal lines for simple tasks; this illustrative structure is useful for complex cases or evaluation (not a required literal schema). Record only applicable meaningful findings, with each required check accounted for. Do not store private inputs or real outputs in the repository.

```yaml
artifact: "[actual file/version identifier]"
target: "[placement and route]"
checks:
  - gate: Q02
    criterion: "[specific visible field]"
    status: PASS | FAIL | UNVERIFIED | NOT_APPLICABLE
    severity: critical | material | minor | optional
    evidence: "[observation + source or reason unavailable]"
    defect: "[if any]"
    action: "[correction if needed]"
    recheck: "[new artifact + actual result, if performed]"
readiness: READY | REVIEW_REQUIRED | PARTIAL | NOT_PRODUCED
limitations: []
```

All example records are placeholders. Keep revision history distinct from final status; a previous PASS can become stale after changing the artifact. Use [revision](revision.md) and [cases](cases.md).
