# WWTP immersive 2.5D — asset generation manifest

Status: planning only. Target is 11 frames (1 L0 + 4 L1 + 6 L2). The Gemini transcript names seven candidate assets but describes six; none of those image files were supplied or verified in this documentation update. Do not mark any frame complete before checking the actual file and rights. No image generation, upload or asset-directory change is authorized by this manifest.

## Style reference

Use an ivory studio background, warm matte concrete, sunlight from one consistent direction, restrained terracotta/cream cutaway strata and clear aqua water with soft caustics. Architectural scene images should feel like museum clay dioramas, not cartoon pipes. Macro images switch to clean product photography: stainless steel, copper, bronze, matte enamel and warm rim light with a consistent backdrop. No baked-in text, equipment identifiers, arrows, numerals or UI. Render labels in DOM/SVG.

Suggested technical target: 16:9 master near 2K, reviewable WebP derivatives and optional AVIF variant. Approximate target 250–450 KB per scene is a starting budget, not a substitute for measuring startup. Load L0 first and lazy-load the rest. Proposed later destination: `frontend/public/wwtp/scenes/` for **public-cleared** images only; verify authorization for any actual facility material before upload.

| Level | Proposed filename | Subject |
| --- | --- | --- |
| L0 | l0-plant-overview.webp | Consistent plant-wide orientation and flow legend |
| L1 | l1-zone-inlet.webp | Inlet and wet-well zone |
| L1 | l1-zone-control.webp | Control and dosing zone |
| L1 | l1-zone-bio.webp | Biological treatment and clarification |
| L1 | l1-zone-effluent.webp | Drying and effluent zone; visually separate sludge and dosing paths |
| L2 | l2-macro-submersible-pump.webp | Educational pump cutaway, not a service diagram |
| L2 | l2-macro-aerator.webp | Educational aerator and bubble visualization |
| L2 | l2-macro-mdb-cabinet.webp | Generic electrical enclosure art, no real panel details |
| L2 | l2-macro-sludge-pump.webp | Educational sludge pump cutaway |
| L2 | l2-macro-chlorine-pump.webp | Educational dosing pump cutaway |
| L2 | l2-macro-vnotch-weir.webp | Generic notch/weir visualization |

## Generation order and QA

1. Approve L0 as master for perspective, palette and light; reference that image for all four L1 frames.
2. Use a single approved equipment cutaway as the L2 finish reference. Match camera direction across linked scenes and leave enough space for callouts.
3. For an image prompt combine: style reference + requested subject + camera framing + approved relationship cues + negative constraints (no baked text, no UI, no actual facility drawing). Never send private references or recognizable material to an external model without authorization.
4. Check consistency, legibility at kiosk/mobile size, hotspot alignment and process-semantic accuracy against the verified domain contract. Art cannot invent a connection, live condition or safety threshold. Record actual filenames, size, version and provenance after assets are supplied.
