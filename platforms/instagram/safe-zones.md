# Safe zones and preview geometry

## Interpret correctly

The source file, the viewport, a cropped thumbnail, and UI overlays are different things. These models are defined by the project to avoid easily predictable failures. Except for explicitly identified platform guidance, the numbers are not official Instagram specifications or a guarantee of how every client renders content.

Origin: top-left. Coordinates are in export pixels. A region `[x0, y0, x1, y1)` is half-open: right and bottom edges are exclusive. Use exact image dimensions and real rendered element bounds (including accents, strokes and shadows when they carry meaning).

## Feed outer spacing

Start with a content margin of about 5% of each canvas dimension (round inward): x = ceil(0.05 W), y = ceil(0.05 H). This is a layout heuristic, not a platform crop. Allow backgrounds, decorative elements and deliberately edge-aligned artwork beyond it when the result remains legible. Keep essential text and required brand marks within the actual image; apply more breathing room as needed.

## Profile preview model

The transition to portrait grid thumbnails and later thumbnail customization is documented by reporting [IG07, IG08]. A current third-party observation [IG09] describes a centered 3:4 grid; the platform has not supplied a universal exact tile rectangle in the consulted official documentation. Use this centered crop as a reproducible approximation, not an assertion that all clients crop identically.

For source dimensions W × H and target thumbnail ratio a = 3/4:

- If W/H > a: visible height = H, visible width = H × a.
- Otherwise: visible width = W, visible height = W / a.
- Center this visible rectangle at (W/2, H/2); when simulating integer-pixel cropping use inward rounding for a conservative critical-content check.

| Feed source | Centered 3:4 rectangle (approximate export pixels) | Main content risk |
| --- | --- | --- |
| 1080 × 1440 (3:4) | [0, 0, 1080, 1440) | No modeled crop |
| 1080 × 1350 (4:5) | [34, 0, 1046, 1350) | Side edges |
| 1080 × 1080 (1:1) | [135, 0, 945, 1080) | Side edges |
| 1080 × 566 (landscape) | [328, 0, 752, 566) | Substantial side crop |

These rectangles represent the full visible region, not ideal typography margins. Maintain additional space inside for the principal title, subject or recognizable identity. At the 120 px thumbnail model, prioritize recognition over full detail legibility. The full feed view must be legible.

An optional centered 1:1 stress test may be helpful for legacy or alternate preview contexts, especially 3:4 feed ([0, 180, 1080, 1260)). Do not require all logistics to fit an unrequested square crop; the main message and identity are the purpose of this stress test.

## Organic story planning region

Official guidance [IG03] recommends avoiding UI overlap but does not publish an exact universal overlay rectangle. The following **project heuristic** deliberately reserves top/bottom/side space for typical organic use. It is not derived from measured devices and must be superseded by actual destination previews when available.

| Margin | Fraction | Inward-rounded pixels at 1080 × 1920 |
| --- | --- | --- |
| Top | 15% | 288 |
| Bottom | 20% | 384 |
| Left | 6% | 65 |
| Right | 6% | 65 |

Critical-content region: **[65, 288, 1015, 1536)**, size 950 × 1248. Ensure essential title, logistics, required logos and any printed action fit inside it. Full-bleed backgrounds and non-critical imagery may occupy the remaining area. If the actual preview or a requested sticker needs more space, expand the clearances or recompose.

The official paid image-ad recommendation [IG05] currently reserves roughly 14% top, 35% bottom and 6% each side. At 1080 × 1920 this yields inward-rounded [65, 269, 1015, 1248). It is recorded for comparison only; advertising placement is outside scope. Do not silently apply the organic region as an ad-safe guarantee or call the ad region an official organic rule.

## Verification

- Use layout bounds if accessible, and inspect pixels of the rendered file. Do not infer safety from the requested prompt or invisible design coordinates alone.
- For raster-only output, simulate a crop or transparent overlay on a temporary review copy and inspect whether important elements remain visible. Never include a test overlay in the delivered graphic.
- Compare to an actual non-published preview when available and authorized. If unavailable, record that only the project model was checked. This is distinct from an unverified model check.
- If a preview is too small to inspect or image analysis is unavailable, mark the relevant visual result UNVERIFIED, not PASS.

See [formats.yaml](formats.yaml) for machine-readable defaults and [verification](verification.md) for arithmetic cases.
