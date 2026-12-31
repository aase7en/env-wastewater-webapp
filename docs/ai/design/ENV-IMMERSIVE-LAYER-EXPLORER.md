# ENV Immersive Layer Explorer — interaction design contract v1.0

Date: 2026-12-31 (พ.ศ. 2569)  
Status: OWNER-REQUESTED DESIGN DIRECTION / REVIEW CANDIDATE; not implementation or release authority.  
Applies to all Worker/Agent profiles (Hermes, Codex, OpenBot, authorized equivalent) when working on ENV Digital Twin exploration. This is an additive contract under the existing Aura design system, not a new application shell.

## 1. Goal / observed reference

The owner wants a convincing exploration of a wastewater treatment plant: enter the plant, select a labelled physical feature, progressively zoom into its area, equipment, cabinet or cutaway, then return or jump to another location using a visual Map. A gallery of unrelated pictures, plain modal swaps, or a flat dashboard is not the desired experience.

Interaction inspiration: Google's Gemini Immersive Explorations, inspected in the browser on 2026-12-31. Observed: a large continuous scene with compact named hotspot pills; selecting a hotspot zooms into that region, changes the title and available hotspots, and updates the back affordance; an optional full-screen relationship Map uses illustrated nodes and dotted links, displays explored count and a distinct current/visited marker, and has zoom/fit controls. These are observed interface behaviors, not claims about the underlying implementation. Adopt interaction principles only; do not reproduce reference content, illustrations, branding, or proprietary code.

Existing ENV 2.5D private preview V21 already established clickable depth labels and retained original artwork. Its exact private revision is retained in the owner-only handoff, not in this public repository. The next step is a continuous spatial journey and relationship map, not a replacement of functionality. Private source images, screenshots, site URLs, hospital layout drawings, patient data and raw operational data must not be published in this public repository. Use approved concept assets in the private candidate workspace.

## 2. Source-of-truth and scope

Read `AGENTS.md`, the current active slice of `docs/ai/CURRENT-WORK.md`, `docs/ai/PROJECT-OPERATING-MAP.md`, `docs/ai/design/ENV-EXPERIENCE-MASTER-PLAN.md`, `docs/ai/design/ENV-PRODUCT-EXPERIENCE-GOAL.md`, and the wastewater process reference `docs/ai/digital-twin/11-UTHAI-ACTIVATED-SLUDGE-PROCESS-KNOWLEDGE.md`. Confirm latest owner-approved changes with actual source before modeling topology. The old drawings can be stale; never infer current physical geometry, asset identity or state from a generated image. Keep actual operational data and simulation separate. Unresolved changes to domain facts belong in a separate domain review.

This document does not activate deferred production lanes, alter claims, authorize clinical or live integration, transfer private assets, or change model/provider spending. Prototype/demo only until reviewed and approved. Existing current work may continue independently. One writer per scope, independent reviewer, exact commit + tests. Do not merge your own implementation or deploy production as part of this brief.

## 3. Interaction language

| Pattern | Required behavior |
|---|---|
| Spatial stage | Existing 2.5D main artwork dominates the canvas. Context UI stays quiet; surrounding operational information remains accessible rather than crammed over it. Preserve the actual illustrations, layer assets and approved visual identity. |
| Anchored hotspot | Named, compact high-contrast pill, small plus/zoom indicator and optional short leader anchored to the actual visible object. On hover/focus/tap, signal the destination and highlight the object. Targets ≥44 CSS px even if pill looks smaller. Never use hover as the only access. No phantom hotspot on unavailable detail. |
| Depth (L0/L1/L2/L3/L4+) | L0 entire plant; L1 process zone; L2 relevant interior or subsystem; L3 individual equipment; L4 verified deeper component/cutaway or clearly labeled conceptual illustration. Terminal level is legitimate; no manufactured depth or fake equipment. Level numbers indicate depth, not a fixed required count. |
| Zoom transition | The clicked anchor defines the camera focus in normalized coordinates. Animate pan/scale of the current image toward that object using transform/opacity; transition to a child image that matches the target. Use a matched crop and preserve object identity, lighting and visual scale; don't shrink/reopen a modal or substitute an unrelated asset. Back reverses the camera transition when possible. If art differs materially, use an honest cross-dissolve labeled conceptual rather than claiming spatial continuity. |
| Navigation | Persistent compact Back, map toggle, exit to overview; breadcrumb identifies path and previous levels. Browser back/forward and deep links to stable node IDs should agree. Back returns to the parent's precise context and focus. |
| Detail | Short Thai-first title and explanation with collapse control and bottom sheet on phone, side/bottom panel on wide screens. Real source/provenance, records and status when actually authorized; otherwise UNKNOWN / SIMULATED. Equipment details and navigation are separate from actuation. |
| Map | Optional full-screen/minimal-overlay relationship graph with thumbnail nodes + Thai names, parent-child links, current ring, visited checkmark, genuine visited count (unique eligible nodes), pan, pinch/wheel zoom, +/−, center/fit, close. Click node to go directly to its scene, restore its path and highlight. Map is spatial inventory/navigation, not water-flow direction. A separate explicit Process view can render directional hydraulic relationships. |
| Progress | Discovery progress is educational; never conflate it with equipment serviceability, inspection completion, compliance, severity or live state. Persist visited node IDs locally only if approved; no sensitive payload. Do not give points or reward safety-critical actions. |

### Example exploration paths (illustrative, not asset records)

- Plant > pump-sump zone > cutaway > selected pump > generic sectional component / equipment-record detail.
- Plant > biological zone > aeration equipment > selected unit > component detail.
- Plant > settling zone > sludge pump group > selected pump > generic cutaway; branch to weir separately.
- Plant > control building > interior > **selected cabinet only** > actual matching interior/cutaway if available. If only a different example cabinet exists, mark that explicitly and never present it as the selected cabinet's actual inner wiring.
- Plant > contact/discharge/drying/dosing zone > relevant asset only; do not invent installed equipment or extra layers.

Every visual node must have at least one visible label for its available children or, at a real terminal node, a clear detail action. If an illustration lacks a validated child image, show an unavailable detail state, not a fake interior.

## 4. Component and data contract

Use existing Aura tokens and primitives rather than a parallel theme. Dark/light support, quiet neutral surfaces, teal/cyan for selection, Amber/Red only for semantic warning/fault, explicit labels/icons in addition to color. Thai body text readable, 16px default and 14px labels; 44px touch/keyboard. Use concise titles and stable geometry. Keep visual hierarchy: scene > labels > orientation > details. No excessive gloss/particles/ornamental effects.

Suggested typed model (adapt to actual repository seams, do not add backend schema):
```ts
type SceneNode = {
  id: string; parentId: string | null; depth: number;
  titleTh: string; descriptionTh: string;
  image: { assetId: string; aspectRatio: number; altTh: string;
    provenance: 'concept' | 'verified'; revision: string };
  hotspots: Array<{ id: string; childId?: string; detailId?: string;
    labelTh: string; anchor: { x: number; y: number }; // normalized 0..1
    camera?: { x: number; y: number; scale: number } }>;
  map: { x: number; y: number };
};
```
Validate unique IDs, parent references, acyclic hierarchy, reachability, coordinate bounds, available authorized asset identities, and one valid target per hotspot. Optional related-node links are separate and labeled. Asset manifest includes exact SHA, source, usage rights, aspect ratio, concept/verified, and allowed audience; original art stays read-only, derived versions retain lineage. Never infer real asset IDs from image names. Store navigation path,current node, visited set and map viewport separately from authoritative telemetry. Lazy-load adjacent child images; show loading/error/retry without losing previous scene.

## 5. Responsive & performance requirements

- Desktop: edge-to-edge scene in existing content region; compact title/detail area; map toggles without losing camera. Keyboard tab order through current visible hotspot list.
- Tablet: scene plus adjustable panel, map accessible without horizontal overflow.
- Phone 360–430 px: touch-first, camera follows target, large taps; no overlapping/clipped labels or pinch conflict with browser scroll. If scene is crowded, use anchored marker + readable list/bottom sheet as equivalent access. Breadcrumb may collapse with explicit available Back. Map pan/pinch plus buttons and accessible list fallback.
- Large display: scale text and scene without stretching or cropping meaning. Check 1920×1080 and wider.
- Motion: prefer CSS transform/opacity and lightweight SVG; ~300–650 ms candidate duration, tune visually, no scroll hijacking, no giant WebGL/3D rewrite. Reduce motion honors OS preferences and skips unnecessary transition while retaining exact navigation. Pause hidden/offscreen animation; reuse optimized images without degrading quality. Decode/preload only current and likely next, no all-images eager load. Benchmark before/after actual route, throttle realistic mobile; capture frame timing, long tasks, memory and asset bytes. Do not claim 60fps on devices not measured.
- Maintain the existing 2.5D artwork and approved flow animation state rules. Separate water-flow geometry from navigation graph; missing daily data remains UNKNOWN, not normal, zero, stopped or live. For shared sludge-pump paths, preserve separate display of return/wasting and event-vs-instantaneous semantics; do not invent valve state. Demonstration uses synthetic fixtures only.

## 6. Acceptance criteria and QA

1. Open overview; 7 zone entries visible through labels; enter by pointer, tap-equivalent and keyboard.
2. Control-building path: L1 building → L2 room → L3 single selected cabinet close view → L4 matching internal art or explicit example/unavailable. Other equipment paths must preserve identity and zoom continuity.
3. Each node is discoverable, labelled and navigable; terminal never points to a dead link. Back and browser navigation restore prior image/anchor, breadcrumb and map current.
4. Map shows thumbnail hierarchy, actual current and visited state; select a different node, back, zoom out/in, center/fit, close; progress counts unique nodes and does not change operational state.
5. 360, 390, 430, 768, 1024, 1440, 1920 px; portrait/landscape and keyboard; no image overflow, touch target <44px, inaccessible focus or obscured status. Test actual real-device iOS when available; distinguish emulation from device.
6. Validate image manifest, graph invariants and state transitions deterministically; run focused integration/Playwright, existing flow-state regression tests, build and diff check. Check reduced motion, no-WebGL, slow/missing assets and return navigation.
7. Compare baseline/after actual performance & screenshots/video for at least overview, room, cabinet, map on desktop/mobile. State exact measured device, build and limitations. No fake PASS; unrun = NOT_RUN.
8. Deliver owner-only interactive demo link, two polished visual options if scope permits, exact commit SHA + test/build evidence + version and independent review. No production change, data/API integration, or public upload of private art without authorization. No dummy commits.

## 7. Reusable worker prompt

PLACEMENT: ENV authorized visual Worker / Codex design-session chat for the next isolated private demo work order  
MODE: CHAT — SUBGOAL / QUEUE  
PURPOSE: Build immersive layer exploration and relationship map using this design contract.  
REPLACE GOAL?: NO  
APPEND TO GOAL?: NO  
INTERRUPT CURRENT WORK?: NO  
SUBGOAL/QUEUE?: YES  
WHEN TO SEND: after confirming ownership, exact latest base, allowed model/provider, and non-overlapping private demo scope.

> Act as a world-class UI/UX Creative Director, interaction designer and frontend engineer specializing in immersive spatial interfaces and trustworthy industrial environmental dashboards. Read the sources and project rules in §2. Use this contract as the acceptance criteria. Inspect the existing approved 2.5D artwork, actual available layer images and current V21 interaction; produce a coherent cinematic exploration, not a carousel or pop-up gallery. Use compact anchored labels, a continuous camera focus zoom with authentic parent/child assets, reversible breadcrumbs, and an illustrated navigable relationship map with actual current/visited state, progress, pan, zoom and center. Start with the building→room→selected cabinet path, then expand to the other known zones and terminal details. Preserve existing flow conditions and unknown-first semantics. Use actual assets, never fabricate missing equipment or infer real telemetry. Propose two suitably distinct treatments (e.g. immersive scene-first vs scene plus compact map dock) if scope permits, with a reasoned recommendation, then build the strongest version as an isolated owner-private demo. Keep it lightweight, accessible, touch-first and responsive; verify actual interaction and measured baseline/after performance. Use flagship design models only for Art Direction and frontend UX: (1) Astra 6.3 Official; (2) Gemini Pro if the first subscription quota is demonstrably exhausted; (3) Astra 6.3 through the approved PAYG route if both subscription quotas are demonstrably exhausted and the approved spending scope applies. An unsupported runtime, absent entitlement, tool approval, or permission denial is not quota exhaustion. Verify current model/provider, entitlement and actual quota; record model identity, exact reason for any fallback and checkpoint before handoff. Never silently substitute, bypass approval, or use paid fallback outside the specified condition. Other authorized models may independently verify evidence or work on non-overlapping non-design tasks. Follow the project ownership + review gate; commit/push exact authorized design/code changes and provide reproducible QA evidence and preview link. Never merge or deploy production, change live data, expose private images or bypass blocked admission. If blocked, separate actionable independent work, report exact evidence and next safe action, do not repeat a HOLD loop.

## 8. Handoff / versioning

This is a stable repository reference for all future ENV visual workers, once reviewed and merged. Do not make each worker reconstruct the user's request from chat. A worker must state the exact doc revision and base SHA used, then link the candidate work order, asset manifest (private when needed), review and evidence. Update this contract only for actual owner-approved design changes. No new frontend release version for docs-only changes.
