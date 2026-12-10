# Capability-aware production routing

Choose a method after understanding the communication need, constraints and available tools. Do not equate any rendering route with a visual style, quality tier or specific provider. Use the user's explicit production constraint when feasible. No mandatory external dependencies.

## Assess actual capabilities
Determine whether the environment can inspect the input, access originals, generate/edit visuals, compose exact text and logos, render vector or raster files, inspect rendered files, measure dimensions, export the requested format and deliver files. Check supported tool behavior instead of assuming it. An advertised ability to create an image is not proof of precise typography or arbitrary dimensions.

## Choose a method by the problem

| Route | Useful when | Principal risks to address |
| --- | --- | --- |
| [Generation / visual editing](generation.md) | Original imagery, atmosphere, complex illustration, expressive visual concept or targeted visual change | Text errors, incorrect marks, fabricated objects or misleading context, format limitations, collateral edits |
| [Deterministic composition](composition.md) | Exact copy, branding, schedules, shapes, tightly controlled layout, repeatability or editable assets | Generic composition, font fallback, collisions, rendering differences, unsuitable assets |
| [Hybrid](hybrid.md) | Artwork needs expressive imagery while text, layout, logos and format need exact control | Wrong image geometry, mismatched typography/image, inaccurate reuse, compositing artifacts |
| [Reuse and recompose](reuse.md) | Authorized assets or approved artwork can be edited, rearranged or converted faithfully | Unnecessary regeneration, lossy cropping, changed identity, missing layers |

The routes overlap and can change within one job. A typographic poster can be composed directly; a complex illustration may use visual generation; a photo-led graphic may simply reuse an authentic image with typesetting. A design generated as a complete image can be acceptable if all critical facts, dimensions and visual checks actually pass. Do not assume one method is always better.

## Switch when evidence warrants
If the actual result fails, locate the cause: exact text error, image semantics, composition, assets, resolution, crop or export. Use targeted edits for local issues; rework the concept when the problem is fundamental.
- Misspelled names, dates, prices, phone numbers or unstable required marks: use exact text/authorized asset composition when available instead of repeatedly asking a stochastic renderer to guess.
- Actual generated scene is misleading: replace with an authorized real asset, a non-documentary concept or a different visual approach.
- Template-like or generic deterministic layout: revise visual concept, type, proportion and image role; do not simply add decoration or switch technologies for novelty.
- Wrong ratio: recompose or render to target; never stretch. Exact platform profile is in [platforms](../../platforms/README.md).
- No image generation: use available original assets, vector/shape/typographic composition or other rendering. Do not claim impossibility solely because one tool is unavailable.
- No deterministic renderer: native image editing/generation may still produce the graphic if text and branding can be verified; otherwise deliver the most faithful feasible output and disclose limitations.
- No raster export: a self-contained, correctly sized editable vector graphic may be a useful fallback where supported, clearly labeled as not the requested raster deliverable. No visual inspection: do not claim a visual pass. No means to create an actual graphic: provide a useful production-ready brief or layout/checklist only as a transparent fallback, not as task completion.

## Safety and output
Keep sources intact. Do not send user source files or private context to a separate external service without authorization, publish graphics or install a provider-specific dependency as a workflow requirement. Use authorized assets. One strong output by default, not all intermediate experiments. Follow [review and delivery](../review-delivery.md) and the [quality gates](../../quality/README.md).
