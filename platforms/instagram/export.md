# Asset export and delivery routes

## Project requirements (all routes)

- Deliver final static, flattened raster graphics at the exact requested profile dimensions in [formats.yaml](formats.yaml). PNG is a suitable project delivery choice for crisp text and illustration; JPEG can suit photography or a route restriction. Preserve an editable source when requested and feasible. Do not claim every client natively accepts every file type.
- Use an opaque, intentionally composed background and sRGB color when possible. Normalize image orientation into the actual raster (rather than relying only on rotation metadata). Preserve visual fidelity, especially type, colors and brand marks. Do not rely on a transparent background being rendered against an intended color.
- If output dimensions differ from target, use an appropriate render/recomposition. A proportional resample is fine if the aspect ratio already matches and resulting quality is adequate. Do not stretch, crop material facts, or scale up a poor image and present it as high-quality.
- Inspect the final exported file, not just the pre-export editor preview. Check dimensions, decoded image type, visible text, actual color rendition and compression artifacts. Do not claim measured file properties without inspecting the file.
- Deliver only the requested content and format variants, identified clearly. Do not publish, schedule, host publicly or transfer assets to an external service.

## Delivery matrix

| Route | Feed | Story |
| --- | --- | --- |
| Native app / unspecified | Default 1080 × 1440 (3:4), PNG or JPEG as project output | 1080 × 1920 (9:16), PNG or JPEG as project output |
| Explicit publishing API compatibility | Default 1080 × 1350 (4:5), JPEG, sRGB, at most 8 MB | 1080 × 1920 recommended, JPEG, sRGB, at most 8 MB |
| Third-party scheduler | Follow documented destination constraints; verify if possible | Follow documented destination constraints; verify if possible |

The native app source [IG01] states that supported feed photos between 320 and 1080 pixels wide retain their resolution range; larger photos are downscaled and unsupported ratios may be cropped. This does not imply lossless processing or an exact platform image encoder behavior.

The official developer reference [IG02] documents the feed image ratio interval 4:5–1.91:1, JPEG, 8 MB, sRGB and width scaling to 320–1440 pixels. For story images it separately specifies JPEG, 8 MB, sRGB and a 9:16 recommendation. Adopt a conservative maximum of 8,000,000 bytes for the project API export check, without claiming a documented binary-byte interpretation.

If a user specifies PNG and API-ready delivery, return the PNG master and a verified JPEG derivative where feasible; avoid unnecessary format conversion for normal native delivery. Inspect the JPEG derivative after compression. If the user requires 3:4 and API readiness, retain the requested 3:4 graphic and, with the user's intent clear, produce a recomposed 4:5 alternative. Otherwise flag the conflict. Do not claim the 3:4 file passes the documented API profile.

Do not guess a particular scheduler's capabilities from the official API alone. Some tools can transform files or may use different workflows. No upload is needed to verify the local project export target; route acceptance remains dependent on the receiving client.

## Multi-file output

Use distinguishable filenames (e.g. `event-feed-3x4.png`, `event-story-9x16.png`, or `event-feed-api-4x5.jpg`). For requested carousels, number slides in agreed order and ensure each has the same selected dimensions. Check each final output independently.

## Accessible accompanying text

A static graphic is not directly readable by a screen reader. An accompanying textual equivalent can be supplied for manual accessibility entry. The current developer reference [IG02, IG04] describes an alt-text field for image posts but excludes stories and reels from that particular feature; do not assume the same support for all surfaces or clients. No actual caption or alt-text publishing is in scope.
