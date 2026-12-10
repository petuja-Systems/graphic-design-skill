# Instagram platform profile

Design for Instagram, not merely resize for Instagram.

Scope: static organic feed graphics and stories. Static multi-image feed sequences are supported as a design option when requested; no video, reels, advertising campaign design, scheduling or publishing. The profile describes asset design and delivery, not an Instagram integration.

Reviewed: 2026-12-10. See [sources and evidence](sources.md) for official sources, access limitations and research.

## Routing

1. Infer the output from the request. Default to an organic feed single image, 3:4 at 1080 × 1440. A story request uses 9:16. A feed-and-story request produces separate compositions. Honor explicit supported formats and avoid unnecessary questions.
2. Determine intended delivery route if known: native app (default) or an API/scheduler that explicitly requires API-compatible assets. Do not silently substitute one aspect ratio for another. If a requested ratio conflicts with a confirmed route requirement, explain briefly and offer/recompose a compatible alternative while preserving the original request when feasible.
3. Read [feed design](feed.md) or [story design](story.md), then apply [safe zones and preview models](safe-zones.md), [mobile readability](mobile-readability.md) and [export requirements](export.md). Use [quality gates](quality-gates.md) against the actual exported graphic.
4. Use [formats.yaml](formats.yaml) as the canonical machine-readable project configuration. Do not mistake project targets for exhaustive platform limits.

## Format profiles

| Profile | Ratio (W:H) | Export pixels | Native app | Documented publishing API |
| --- | --- | --- | --- | --- |
| Feed portrait (default) | 3:4 | 1080 × 1440 | Within documented range | Outside documented ratio range |
| Feed portrait alternative | 4:5 | 1080 × 1350 | Within documented range | Within documented range |
| Feed square | 1:1 | 1080 × 1080 | Within documented range | Within documented range |
| Feed landscape (explicit request only) | ~1.91:1 | 1080 × 566 | Within documented range | Within documented range |
| Story | 9:16 | 1080 × 1920 | Recommended | Recommended for image stories |

The landscape raster is slightly narrower than the 1.91:1 limit (1080 / 566 ≈ 1.9081); use this precise target, not a rounded ratio that exceeds the limit.

Native app photo guidance [IG01] supports 320–1080 px width and aspect ratios between 3:4 and 1.91:1. The developer reference [IG02] specifies a different feed-image range: 4:5 through 1.91:1 and JPEG. The official story guide [IG03] recommends 9:16, 1080 × 1920. A third-party uploader may support different formats, convert or impose additional limits; do not make a blanket compatibility promise.

## Read next

| Task | Resource |
| --- | --- |
| Feed graphics, profile thumbnail and optional carousel | [feed.md](feed.md) |
| Full-screen story graphics | [story.md](story.md) |
| Preview geometry, overlay avoidance, crop safety | [safe-zones.md](safe-zones.md) |
| Mobile review sizes, typography and accessibility | [mobile-readability.md](mobile-readability.md) |
| File types, color space and delivery routes | [export.md](export.md) |
| Actual-output checks and repair | [quality-gates.md](quality-gates.md) |
| Reproducible profile test cases | [verification.md](verification.md) |
| Source register and maintenance | [sources.md](sources.md) |

Use platform-independent [design knowledge](../../knowledge/README.md) for art direction. Do not impose a common aesthetic on otherwise unrelated event graphics.
