# QA decision cases (text only)

Fictional expected outcomes for checking the review policy, not actual artifact tests or evidence of cross-agent performance. Where a case mentions a checked result, that observation is hypothetical. The rest of the required gates are assumed satisfied only for isolating the case unless stated otherwise.

| ID | Hypothetical observation | Gate / severity | Expected decision and correction |
| --- | --- | --- | --- |
| QC01 | First output meets every applicable required check, with no meaningful weakness. | Q12 PASS | READY without another render. |
| QC02 | A beautiful carnival poster has a wrong date. | Q02 critical FAIL | REVIEW_REQUIRED; fix actual text and recheck all facts, then assess again. |
| QC03 | Date exactly matches supplied coherent brief; external research is unavailable and independent corroboration is not necessary for this task. | Q02 transcription PASS; external corroboration UNVERIFIED if attempted, otherwise NOT_APPLICABLE if irrelevant | READY possible; do not claim independent verification, mention relevant limits. |
| QC04 | Current official edition conflicts with supplied time; agent cannot reconcile. | Q02 critical UNVERIFIED for authoritative value | REVIEW_REQUIRED; clarify/research; do not silently substitute. |
| QC05 | Required sponsor mark has incorrect letters despite matching colors. | Q03 critical FAIL | REVIEW_REQUIRED; use authentic authorized asset and recheck. |
| QC06 | Final image opens, but size metadata/dimensions cannot be measured or otherwise established. | Q04 critical UNVERIFIED | REVIEW_REQUIRED; obtain evidence or disclose missing check. |
| QC07 | Clear event name but material time and price readable only when zoomed. | Q05 critical FAIL | REVIEW_REQUIRED; reflow and improve type/contrast; reduced-scale review again. |
| QC08 | Poster has expressive distorted title letters, but all meaning and necessary facts remain clear and genre fit is justified. | Q06/Q07 PASS if actually checked | No anti-pattern failure merely for expressive typography. |
| QC09 | Elaborate repeating pattern and multiple elements form a legible deliberate hierarchy. | Q07/Q08 PASS if actually checked | No simplification quota; READY if rest passes. |
| QC10 | Event graphic elegant but irrelevant generic visual suggests wrong event type. | Q08 material FAIL; Q03 critical if materially false | REVIEW_REQUIRED; revise visual idea not just effects. |
| QC11 | Reviewer prefers muted colors; lively palette is justified and legible. | Preference, not FAIL | No required change. |
| QC12 | Minor nonfunctional spacing irregularity; otherwise valid. | Q07 minor FAIL | READY possible; fix if useful, not required to restart. |
| QC13 | User only requested an updated time but layout and colors were unnecessarily changed. | Q01 critical FAIL if explicit preservation constraint | REVIEW_REQUIRED; restore approved design and edit delta. |
| QC14 | Feed output passes but story has text obstructed in modeled safe area. | Q10/IG-G06 critical or material FAIL according to content | PARTIAL if feed independently usable; story needs reflow. No whole-set readiness. |
| QC15 | Modeled feed crop checked; live client unavailable, not required. | IG-G05 model PASS; distinct live check optional UNVERIFIED | READY possible; do not claim live preview verified. |
| QC16 | OCR reads correct text but final glyphs overlap and necessary details invisible. | Q05 critical FAIL | REVIEW_REQUIRED; OCR does not outweigh actual visual defect. |
| QC17 | Essential QR booking code cannot be decoded by available tools. | Q02/Q05 critical UNVERIFIED | REVIEW_REQUIRED; verify actual destination/function or use verified explicit alternative if authorized. |
| QC18 | Agent can write an editable vector but cannot make requested raster; source is available. | Q04 required raster absent | NOT_PRODUCED for raster; deliver labeled editable alternative if useful. |
| QC19 | Agent can deliver a file but cannot inspect its actual visual content. | Q05/Q12 critical UNVERIFIED | REVIEW_REQUIRED; no claim of reviewed publication-ready output. |
| QC20 | Correction fixed a headline but inadvertently clipped the venue in re-export. | Q02/Q05 critical FAIL on final version | REVIEW_REQUIRED; previous PASS is stale, fix and recheck. |
| QC21 | User requests alt text; inaccurate text equivalent omits eligibility. | Q11 critical FAIL | REVIEW_REQUIRED for complete deliverable; correct equivalent. |
| QC22 | Two visible issues: minor punctuation discrepancy and source date uncertainty. | Q02 summary FAIL (minor); separate critical UNVERIFIED | REVIEW_REQUIRED regardless of summary or aesthetic rating. |

Use [gates](gates.md), [evidence](evidence.md) and [revision](revision.md) to reason about new cases. Actual tests with rendered output, baselines and reviewer assessments belong to M7.
