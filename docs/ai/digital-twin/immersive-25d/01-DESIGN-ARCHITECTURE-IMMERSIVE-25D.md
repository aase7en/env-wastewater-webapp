# WWTP Immersive 2.5D Monitor — design & architecture

Status: DESIGN_ONLY / NOT_CLAIMED. Recorded 2026-12-21 from the owner's Gemini design brief, adapted for the public repository. Planning only; does not activate a work order. Approved schematic, installation details and field evidence are verified separately by the owner and are not embedded here.

Companion documents: [asset manifest](02-ASSET-GENERATION-MANIFEST.md) · [future agent prompt](03-CODEX-ANTIGRAVITY-MASTER-PROMPT.md).

## Product direction

An operational monitor first, an immersive engineering explainer second. Use pre-rendered isometric and macro cutaway stills with DOM/SVG overlays and optional Canvas 2D. Do not add Three.js, WebGL, or 3D meshes to this proposed surface. The existing optional 3D runtime and archived V3 prototype remain unchanged. Use a dedicated preview before proposing any production route replacement.

- L0: plant overview. L1: four zone cutaways (inlet, control, biological treatment, effluent). L2: six equipment or process cutaways; see the [asset manifest](02-ASSET-GENERATION-MANIFEST.md).
- Use warm ivory, matte sandstone and calm aqua water in the light theme; deep obsidian and smoked glass in night/kiosk mode. Use readable Thai labels and tabular mono figures for telemetry; keep contrast clear on top of art. Prefer existing design tokens over introducing a second design system.
- One responsive 16:9 stage and normalized reference space (1920×1080) for images, SVG paths, hotspots and optional Canvas 2D. Coordinate transformations for resize, zoom and pan must be shared by all layers.
- Hover/focus: use a crisp base plus a masked blurred duplicate, a subtle optical spotlight, leader line and short callout. Tap/keyboard need equivalent interaction. Alert text and action controls must never be obscured by blur or animation.
- Click/tap navigates overview → zone → cutaway with a focal zoom and crossfade; breadcrumb, Back and Escape support return. A no-motion path is required. Motion/blur values from the concept are tunable design targets, not product gates.
- Four separately switchable **semantic flow layers**: water, power, chlorine dosing and sludge. Controls such as “all layers” are not a fifth semantic stream. Use slim trails and gentle optional aeration bubbles; pause animation on hidden tabs, degrade on slower devices. Never imply a real flow, alarm or equipment state from decorative motion, an aggregate reading or a simulated condition.

## Monitor, equipment detail and entry

- Monitor and kiosk: keep key status, observation age, units and source visible. Distinguish normal/attention/alert from latest/manual, historical, simulated, stale and unavailable. Color is secondary to labels. Idle spotlight patrol may be considered after the core monitor works; pause on interaction, reduced motion or alert.
- Equipment inspector: desktop side panel, mobile sheet; latest data, 7/30-day trend, reviewed nameplate references and maintenance context when available. Never make a generated cutaway a service or safety reference.
- A separate data-entry affordance (desktop dialog / mobile stepper) should not fight the canvas. Keep existing daily-entry, auth/RLS, offline draft, Undo and validation behavior intact. Proposed grouping: control/electricity/dosing, inlet/metering, process-water quality, and utilities/drying-bed records. No new schema, thresholds, device control or write access in the first slice.
- Keep Supabase-first and reuse the current typed twin contracts, provenance and selectors. Realtime delivery of a manually entered record is **not live sensor data**. Validate actual bindings, meter calculations, alarm conditions and threshold policy with the owner before implementation; unknown is not zero or normal. See the [existing architecture](../01-MASTER-ARCHITECTURE.md).
- A future preview-only calibration tool may position pins, focus masks and SVG paths in the shared coordinate space and export reviewable scene JSON. No production toggle or writes by default.

## Smallest preview slice

Use public-safe synthetic inputs and placeholder assets for L0 → one biological-treatment zone. Show three clearly distinct fixture states (normal, over threshold, stale), Back/Escape and mobile/keyboard/reduced-motion equivalents. Preserve the current dashboard and existing save/Undo behavior. Move onto the full set of scenes only once legibility, data honesty and overlay alignment pass for desktop and narrow mobile.

No public site drawings, actual telemetry or site photos are included here. Link source material only through owner-approved private access.
