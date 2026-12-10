# Instagram

Design for Instagram, not merely resize for Instagram.

## Initial output profiles

These are project export targets, not a comprehensive statement of every accepted platform format. Verify current official platform documentation when relevant, particularly before finalizing a production profile.

| Profile | Aspect ratio | Target pixels |
| --- | --- | --- |
| Feed portrait (default) | 3:4 | 1080 × 1440 |
| Feed portrait alternative | 4:5 | 1080 × 1350 |
| Feed square | 1:1 | 1080 × 1080 |
| Story | 9:16 | 1080 × 1920 |

Use [formats.yaml](formats.yaml) as the initial machine-readable format table. Respect explicit format requests; a feed-and-story request produces separate compositions. Publishing integrations may impose different limits; this skill produces graphics, not uploads.

## Initial design requirements

- Prioritize mobile reading and clear information hierarchy.
- Inspect at reduced display scale, not just at export resolution.
- Leave sufficient breathing room and avoid placing important content against edges.
- For stories, leave clearance for interface elements above and below content; verify against current platform guidance and intended display. For feed, consider profile preview crops.
- Recompose for each requested ratio; preserve content and visual identity, not exact placements.
- Verify actual exported dimensions before claiming a pass.

Detailed safe-zone specifications, current authoritative sources and device/preview tests are planned for M3.
