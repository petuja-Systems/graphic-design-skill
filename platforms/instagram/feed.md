# Organic feed design

## Purpose and viewing surfaces

A feed graphic is an independent communication object seen in a scrolling feed, in a detail view and often as a profile thumbnail. The full image and the profile crop are separate viewing surfaces.

The official app photo range [IG01] and 2025 announcement reported by independent publications [IG06] support a 3:4 portrait graphic. It is the default project profile, not a claim that the ratio always maximizes reach. A 4:5 design is the default alternative for documented publishing API requirements [IG02]; 1:1 is valid when requested. Use landscape only when explicitly selected or required.

## Compose for the feed

1. Determine the primary message, the next information required to act, and supporting logistics. Use [visual hierarchy](../../knowledge/visual-hierarchy.md), [composition](../../knowledge/composition.md) and [typography](../../knowledge/typography.md).
2. Make the graphic understandable without relying on the caption being visible: identify the event or announcement, key date/time/location/action as relevant. Preserve other required facts; a supplemental caption may duplicate them but is not an excuse to omit source content.
3. Use a single strong focal region or a purposeful hierarchy of multiple elements. Avoid making a large distracting image or decorative headline more prominent than the actual message solely to stop scrolling.
4. Use the complete requested canvas with intentional outer spacing. Full-bleed images and decorative forms may extend to edges. Keep important text and marks away from edges unless deliberately tested.
5. Inspect a reduced feed view and the geometric centered 3:4 profile-crop model in [safe zones](safe-zones.md). In the small profile thumbnail, the identity and primary message should remain apparent. Do not require every detail to be readable in a thumbnail: they must remain readable in the full mobile feed view.
6. If actual profile preview information is available from the intended client, use it instead of the model. Thumbnail controls and crop behavior change [IG07, IG08]; do not claim a simulated crop reproduces every account.
7. For 4:5, square or landscape formats, choose a composition that survives the target profile crop as far as feasible without sacrificing the requested full image. If a user supplies an immutable layout that does not survive, flag the concern rather than changing the approved content without authority.

## Static carousel (only if requested or authorized)

A single graphic remains the default. For a multi-image sequence, plan the sequence around communication needs: the first slide sets context, later slides explain or organize details. Do not divide a single high-density poster into arbitrary crops. Give every slide a coherent composition, consistent dimensions, recognizable visual language and an understandable reading order. Include all agreed material facts across the set, with no confusing duplication.

The current developer guide [IG04] documents up to 20 carousel items and image cropping based on the first image. This is not a universal scheduler limit. Use an explicit destination limit if supplied; do not automatically assume an integration supports 20 or native 3:4. Avoid mixed aspect ratios by default. Check actual slide count, order, dimensions and first-slide crop. Use ordered filenames when delivering multiple files.

Do not convert a single-image assignment into a carousel to avoid a design challenge without permission. Adapt the content structure first; ask only when the constraints are genuinely incompatible.

## Evidence and limits

Mobile newsfeed eye-tracking research [MR03] indicates that attention to post components varies with device and environment. The study is a different feed and a student sample, so it supports considering viewing context rather than a universal rule about where viewers look. Research on attention to Instagram posts [MR04] is context-specific and does not establish a general engagement formula or a fixed viewing time.

See [mobile readability](mobile-readability.md) and [quality gates](quality-gates.md).
