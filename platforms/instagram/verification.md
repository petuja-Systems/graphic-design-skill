# Platform profile verification

These are deterministic design-profile checks, independent of any particular rendering or analysis tool. They test routing, dimensions and geometric models; they do not demonstrate actual app rendering, human legibility or successful publishing.

## Routing cases

| Input | Expected |
| --- | --- |
| Existing event poster, no requested placement | Feed portrait, 1080 × 1440, native-app default |
| Explicit square feed | Feed square, 1080 × 1080 |
| Explicit 4:5 feed | Feed portrait alternative, 1080 × 1350 |
| Explicit supported landscape | Feed landscape, 1080 × 566 |
| Explicit story | Story, 1080 × 1920 |
| Feed and story | Two independently composed outputs, 1080 × 1440 and 1080 × 1920 unless other feed ratio requested |
| API-ready feed, no explicit aspect ratio | Feed portrait alternative, 1080 × 1350, JPEG/sRGB, byte target ≤ 8,000,000 |
| API-ready feed plus explicit 3:4 | Flag conflict; preserve requested 3:4 and offer/produce separate 4:5 alternative when intent permits |
| API-ready story | Story, 1080 × 1920, JPEG/sRGB, byte target ≤ 8,000,000 |
| Requested 3:4 carousel in native app | Same 1080 × 1440 dimensions per slide; route limit checked if needed |
| Requested unsupported platform or video | Explain current scope; do not claim support |

## Format and route examples

For feed, compare width/height with the inclusive documented interval for the route. Story is a separate profile.

| Dimensions | Ratio | Native feed range | API feed range |
| --- | --- | --- | --- |
| 1080 × 1440 | 0.75 | Pass | Fail |
| 1080 × 1350 | 0.8 | Pass | Pass |
| 1080 × 1080 | 1 | Pass | Pass |
| 1080 × 566 | ~1.9081 | Pass | Pass |
| 1080 × 565 | ~1.9115 | Fail | Fail |
| 1080 × 1920 | 0.5625 | Fail | Fail (use story profile) |

For API-ready assets, 8,000,000 bytes passes the conservative project size check; 8,000,001 bytes fails that check. PNG fails the direct JPEG requirement even when dimensions match. A JPEG passing geometry does not establish actual route acceptance; check remaining properties and delivery context.

## Geometry cases

Using the algorithm in [safe zones](safe-zones.md), inward-round each crop boundary and verify the four feed profile rectangles:

| W × H | Centered 3:4 crop rectangle |
| --- | --- |
| 1080 × 1440 | [0, 0, 1080, 1440) |
| 1080 × 1350 | [34, 0, 1046, 1350) |
| 1080 × 1080 | [135, 0, 945, 1080) |
| 1080 × 566 | [328, 0, 752, 566) |

For story at 1080 × 1920, organic overlay-margin fractions in [formats.yaml](formats.yaml) yield [65, 288, 1015, 1536) and size 950 × 1248. The comparison-only paid guidance yields [65, 269, 1015, 1248).

Synthetic geometry checks (not actual artwork):

| Model | Essential element box | Expected |
| --- | --- | --- |
| Organic story | [100, 400, 900, 600) | Inside |
| Organic story | [65, 288, 1015, 1536) | Inside, exactly at model boundary |
| Organic story | [100, 200, 900, 400) | Outside top |
| Organic story | [100, 1500, 900, 1600) | Outside bottom |
| Organic story | [30, 400, 900, 600) | Outside left |
| Organic story | [100, 400, 1040, 600) | Outside right |
| Square feed, 3:4 preview | [200, 100, 800, 300) | Inside |
| Square feed, 3:4 preview | [50, 100, 500, 300) | Outside left |

Inclusion uses x0 ≥ region.x0, y0 ≥ region.y0, x1 ≤ region.x1 and y1 ≤ region.y1, with nonempty bounds. Real visual elements may require extra space; geometry alone is not legibility.

## Mobile-size arithmetic

For a 1080-wide image, 360 px is exactly one-third scale, 320 px is ~29.63%, and 390 px is ~36.11%. Verify a 1080 × 1440 feed image becomes 360 × 480 at the primary review width; a story becomes 360 × 640. An actual 36-pixel glyph becomes 12 pixels at that scale; this is not a minimum font size.

## Verification scope

During M3, verify the configuration, profile arithmetic, crop geometry, cross-references and route consistency. The actual generated asset must still pass [quality gates](quality-gates.md). Live-account preview variants, real upload behavior, human-reader evaluation and cross-agent design performance are not established by these cases. No sample artwork or private user files are required.

M3 implementation check (2026-12-10): 36 deterministic assertions passed, covering the five configured dimensions, six feed-ratio checks, five crop rectangles, margin rounding and region sizes, synthetic containment checks, mobile scaling, route defaults, byte targets, MIME choices and the documented API carousel limit. These were evaluated from the configuration and formulas; they were not visual, native-app or API-upload tests.
