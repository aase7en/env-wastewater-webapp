# UTH[AI]-ENV — Unified Roadmap

Last updated: 2026-11-12
Status: PROJECT ROADMAP SSoT

## Goal

Evolve the existing production app into the user-confirmed Hospital Environmental Intelligence Platform without discarding working operational workflows, the Digital Twin foundation, data-honesty rules, security/privacy boundaries, or mobile field usability.

This roadmap is sequential authority for planning, not permission to edit every lane in parallel. Each production milestone is executed through bounded work orders in `CURRENT-WORK.md` under `ENV-ENGINEERING-LOOP.md`.

## Authorization note — 2026-08-27

The user explicitly authorized continued ENV development toward the project goal. Earlier deferred lanes may now be **planned and activated one bounded slice at a time** when their dependencies and ownership gates are satisfied. This does not authorize overlapping writers, speculative scope expansion, bypassing review, or collapsing multiple milestones into a mega-PR.

## Milestone map

```mermaid
flowchart TD
    F[Foundation / P1 stabilization\nCOMPLETE] --> A[ENV-ARCH-001\nOperating Architecture + Graph + Roadmap]
    A --> M1[ENV-MOBILE-001\nWastewater DailyForm mobile-first]
    M1 --> M2[ENV-MOBILE-002+\nOther field modules by domain]
    A --> C1[ENV-CMD-001\nCommand-center composition contract]
    C1 --> C2[ENV-CMD-002\nOverview vertical slice]
    C2 --> W1[ENV-WASTE-CARBON-001\nWaste/Plastic/Carbon/T-VER slice]
    C2 --> F1[UX-FLOW-P001\nWastewater truthful flow slice]
    C2 --> O1[ENV-OPS-001\nOperations board]
    A --> T2[DT-VIS-P002/P003\nTwin visual continuation]
    A --> E1[ENV-INT-P001\nExternal source/provenance contract]
    E1 --> H1[ENV-HAZARD-001\nHazard Map slice]
    C2 --> R1[ENV-RESOURCE-001\nResource Explorer]
    E1 --> N1[ENV-NET-001\nSystem/Data Network]
    M2 --> SYS[ENV-SYSTEM-001\nCross-surface E2E + hardening]
    W1 --> SYS
    F1 --> SYS
    O1 --> SYS
    T2 --> SYS
    H1 --> SYS
    R1 --> SYS
    N1 --> SYS
    SYS --> REL[ENV-RELEASE-001\nMilestone repo-health / graph audit / production verification]
```

## Completed foundation

### Foundation and stabilization — COMPLETE

Merged work already provides:

- Supabase-first production architecture;
- Auth/RLS and pending-user controls;
- working wastewater CRUD/history/reporting/dashboard;
- Digital Twin foundation and first site-authentic visual slice;
- analytics kit;
- responsive header/navigation scale remediation;
- PHI/provider safe-boundary remediation;
- alert unread idempotency remediation;
- exact-branch Playwright CI behavior;
- goal-first engineering loop, defect memory and prototype north star.

Do not reopen completed WOs without new evidence.

## M0 — Project operating architecture

### ENV-ARCH-001 — Operating Architecture + Graph + Roadmap

**State:** COMPLETE — merged via PR #39 as `08db62c821cf7b95aaeb373c603d77ccc4d9b98a`.

Goal:

- provide one resumable project operating index;
- map current runtime/system architecture;
- map dependencies, ownership, risks, evidence and lineage;
- record current-state route/form/dashboard inventory;
- create unified roadmap and critical path.

Deliverables:

- `PROJECT-OPERATING-MAP.md`;
- `architecture/SYSTEM-ARCHITECTURE.md`;
- `graph/PROJECT-GRAPH.md`;
- this `ROADMAP.md`;
- `research/CURRENT-STATE-INVENTORY-2026-08-27.md`;
- updated AGENTS/CURRENT-WORK/HANDOFF references.

No production source changes in this WO.

## M1 — Mobile-first operational recording

### ENV-MOBILE-001 — Wastewater DailyForm mobile-first completion

**State:** COMPLETE — PR #40 merged as `74675a532a871c7bba78de15eccb35b6b0ba433b`; post-merge test/E2E/Pages deployment and live auth-gated production smoke passed.

**Priority:** P0 product-experience slice after ENV-ARCH-001.

Why first:

- daily wastewater recording is the densest observed operational flow;
- field users primarily use phones;
- source shows multiple unconditional two-column grids at phone widths;
- correctness/hydration semantics are already strong, so layout/interaction can improve without redesigning the data model.

Bounded objective:

- make full DailyForm completion practical at 360–430 px;
- preserve all current form/data semantics;
- stack or selectively group numeric fields by mobile priority;
- preserve sticky actions without obscuring content;
- prove no horizontal overflow;
- add real-user phone E2E for input, validation, save/error interaction and edit-hydration protection.

Likely owner split:

- GPT: responsive/UX contract + review;
- Visual implementation owner: responsive layout/interaction;
- Core Engineering only if test/data semantics require it.

### ENV-MOBILE-002+ — Domain form convergence

**Completed bounded slice:** `ENV-MOBILE-002` — Chemical form. PR #42 reviewed exact head `795aefcf86442029923be87110831e08c589ad8d`, merged as `f26c753a6e49a65dfc9e5d43a482380f79dece0c`, post-merge test/E2E/Pages green, deployment `6136344674` successful, and live mobile production smoke passed. Contract: `docs/work-orders/ENV-MOBILE-002-CHEMICAL.md`.

**Completed bounded slice:** `ENV-MOBILE-003` — Water Supply. PR #44 reviewed exact head `5cd8f4aa304812868a669bab614177f8a4525c1b`, merged as `d3034d83954ec8287b9dab561f7802668207d23e`, post-merge test/E2E/Pages green, deployment `6137172294` successful, and live 390px deployed-bundle smoke passed without real writes. Contract: `docs/work-orders/ENV-MOBILE-003-WATER-SUPPLY.md`.

**Completed bounded slice:** `ENV-MOBILE-004` - Fuel. PR #46 reviewed exact head `8e871d225a67f1da2a1c143556c2b34aaf9e90c6`, merged as `57f0bb3dd5c9a7e74ee0deb84bb166b215a8706a`; post-merge test/E2E/Pages are green, deployment `6142569782` succeeded for the exact merge SHA, and live 390px root-to-client deployed-bundle smoke passed with mocked REST/no real writes. Contract: `docs/work-orders/ENV-MOBILE-004-FUEL.md`.

**Completed bounded slice:** `ENV-MOBILE-005` - Garden. Fresh review APPROVED exact head `327ae8b541f3e29f5727acc7edb3ed76b12f20bc`; PR #48 merged as `001ef532b1203b3bd2def7c28bdd6845a948dec8`; exact merge-SHA test/E2E/Pages are green; deployment `6150037544` succeeded; live 390px root-to-client deployed-bundle smoke passed with mocked REST/no real writes. Garden data/schema/carbon/shared-shell semantics remain unchanged.

**Completed bounded slice:** `ENV-MOBILE-006` — Garbage. External GLM-5.3 MAX APPROVED exact head `e723d07359ebd8c1ddb7fed772c083ee1b0e32db`; PR #63 merged as `c975291c59e9c462120948af60c7ae04d5b2fbeb`; exact-main test/E2E/Pages and deployment `6199171927` succeeded. Live root-to-client 360/390px deployed-bundle probes passed with mocked REST/no real writes, 9/9 labels, >=44px Save/Delete, and no settled document overflow. Direct Pages deep-link retains the known shared ModuleDock/404-to-SPA settling observation and is not a Garbage-page regression. Contract: `docs/work-orders/ENV-MOBILE-006-GARBAGE.md`.

**Completed bounded slice:** `ENV-MOBILE-007` — Safety. External GLM-5.3 MAX independently APPROVED exact head `a81f4c1d6090b79094f7f07bebfc65dca1b36b3f`; PR #65 merged as `2194411c4cc2e63eefc89218328d34116a2b7b81`. Exact-main test/E2E/Pages succeeded, including full Playwright 115/115, and live deployed root-to-client 390px smoke passed with mocked REST/no real writes, 7/7 label associations, 48px Save and no settled document overflow. Safety Core/import/schema/RLS/alert/date/count/boolean/shared-shell semantics remained unchanged. Contract: `docs/work-orders/ENV-MOBILE-007-SAFETY.md`.

**Closed Core prerequisite:** `FOOD-CORE-001`. GLM-5.3 MAX implemented and GPT-5.6 Sol independently APPROVED exact head `459890276f0b7dece784755665448f5f0222fbb6`; PR #66 merged as `09f2603308255879e2989ae25c985b7b75ddd118`. Exact-main test/E2E/Pages succeeded (E2E 115/115). Production migration applied 4/4 OK after a zero-row/zero-invalid preflight; both Food categorical CHECKs are live/validated, reagent trigger definition is unchanged, and no environmental rows were mutated. Reagent stock decrement remains dormant pending separate hardening.

**Completed bounded slice:** `ENV-MOBILE-008` — Food. Fresh exact-SHA review APPROVED PR #68 head `d894c58611ba455f813d4e8c5698098ebc64f5c4`; expected-head merge produced `73f76cd42636be0253c0a2e4a9c906d8fe164582`. Exact-main test/E2E/Pages succeeded, including a clean **124/124** full Playwright run. Live deployed root→client probes at 360/390/430 passed with mocked REST/no real writes and document/body width equal to viewport. Direct Pages `/food` deep-link retains the known hosting/shell-path geometry signal and is tracked separately from Food content. `FOOD-CORE-001` remains CLOSED/LIVE VERIFIED; Food Core/import/schema/RLS/reagent-trigger/shared UI were unchanged. Building remains `DECISION_REQUIRED` until the `repair_needed` → `core.repair_request` contract is settled.


After Mobile-001 provides a proven pattern, audit and improve one domain per WO, prioritized by field frequency and control density:

1. Chemical;
2. Water Supply;
3. Fuel;
4. Garden / Garbage;
5. Food / Safety / Building.

Do not create one giant all-forms PR.

## M2 — Shared command-center composition

### ENV-CMD-001 — Responsive command-center composition contract — COMPLETE

PR #70 exact reviewed head `260c60862842f47fe1ff67e6fd511c61efb20be7` independently APPROVED Standards + Spec/Product/Data-honesty and merged with expected-head guard as `c9542b2fc51e25bf30b2b0e68b38a91c35192b92`; exact-main post-merge test `33623435110` succeeded. The contract fixes responsive page/panel hierarchy, orthogonal availability/freshness/provenance/operational-status semantics, real-route drill-down, no fake global live/normal state, and no second Overview R3F Canvas. No production code/schema/provider/data writes occurred.

### ENV-CMD-002 — Hospital Overview command-center vertical slice — COMPLETE

PR #73 final reviewed head `28f3b5aaed21b87684280744a1023d97fb6fb84a` merged with expected-head guard as `ff9e6672e4f194ced6d5288f7726033c56de1e18`. Exact-main test succeeded, E2E **133/133 PASS**, Pages/deployment succeeded, and production bundle smoke confirmed the new Command Center. The slice now provides responsive situation/action/evidence hierarchy, truthful latest-record and monthly-period semantics, real drill-downs, and a lightweight Twin/Process entry without a second Canvas.

## M3 — Signature environmental intelligence slices

### ENV-WASTE-CARBON-001 — Waste / Plastics / Carbon / T-VER

Dependency: inventory actual waste/plastic/carbon/T-VER contracts first.

Target: prototype-inspired integrated view for waste categories, emissions and evidence readiness, but never invent T-VER eligibility/status or carbon factors.

### UX-FLOW-P001 - Wastewater environmental flow - CLOSED / MERGED

Final reviewed head `c60d3af50b6d5a9317efa3fdbae953233ee61b8a`; expected-head merge `eaf7fe4469868400e913d2690aee8bd5cdff06d4`. The production `/flow` surface now separates latest recorded daily quantity evidence from structural Activated Sludge topology; missing quantities remain unavailable, discharge boolean never becomes volume, influent is not propagated downstream, and chlorine dosing is a separate structural chemical edge with no inferred dose/activity.

### ENV-OPS-001 - Operations board - CONTRACT MERGE READY

Contract archaeology is complete. `ENV-OPS-001A` is the first implementable vertical slice: a read-only Operations Attention Board that presents unresolved repair requests and wastewater threshold events as distinct source-local concepts. Generic incident/CAPA/assignee/severity/evidence linkage remains unavailable rather than fabricated; Building inspection-to-repair linkage stays Ultra-owned / decision-gated and outside this slice.

## M4 — Digital Twin continuation

### DT-VIS-P002 / P003

Continue existing approved Digital Twin direction without replacing it with a 2D dashboard.

Dependencies/guardrails remain in `docs/ai/digital-twin/03-MICRO-STEP-BOARD.md` and process-knowledge SSoT.

**P003 design target — user-confirmed 2026-09-10:** evolve the existing operational panel hierarchy into a **Spatial Status Callouts + Evidence Panel** pattern:

- keep the Digital Twin / plant spatial object as the dominant orientation surface when spatial context is useful;
- anchor concise status callouts only to validated asset/domain/source identifiers;
- selecting a callout may focus the mapped asset and reveal accessible evidence, source, freshness, trend/history, and next-action detail;
- staged diagnostic reveal may improve comprehension but must never imply realtime scanning or LIVE telemetry without an actual live source;
- keep `LIVE`, `LATEST`, `HISTORICAL`, `SIMULATED`, `STALE`, and `UNAVAILABLE` explicit; color remains a secondary cue;
- desktop may use anchored spatial composition, tablet should support split spatial/detail views, and mobile must recompose callouts into ordered lists/drawers/bottom sheets rather than crowding the Canvas;
- all decision-relevant content must remain available through DOM/Process/Data fallback when WebGL or motion is unavailable.

P003 should connect the completed Command Center with future Operations and Analytics surfaces; it must not create a second competing dashboard architecture.

Twin work may run parallel to independent non-overlapping slices only after ownership graph review.

### ENV-VIS-STORY-001 — Interactive Environmental Visual Storytelling (PLANNING / NOT CLAIMED)

Owner-approved roadmap planning entry (Issue #110, 2026-10-08): connected to
M4 Twin continuation and M3 Environmental Flows; **planning/backlog only — no
implementation claim, release approval, or WIP override is granted by this
entry.** Staged backlog (sequenced, not concurrent execution authority):

- **Stage 1 — ENV-VIS-STORY-001A Animated Process Infographic (foundation):**
  animate PROCESS EXPLANATION of the Activated Sludge process — structural
  teaching motion only, NEVER current flow, measured speed, or live state;
  bypass and emergency routes stay visibly uncertain (no active-flow
  animation unless an approved simulation or observed state supports it).
  Reuse CANDIDATES (mapping left to the 001A Work Order — these are distinct
  surfaces, not one composition): the DOM `/flow` story
  (`flow/EnvironmentalFlowStory.tsx`), the SVG Process diagram
  (`pfd/ProcessFlowDiagram.tsx`), the Twin + P003 Spatial Status Callouts
  (one aeration asset today — NOT a full-process surface), design tokens,
  and stable process identifiers from the process-topology SSoT. 001A EXCLUDES
  new Twin water-material/equipment motion unless DT-VIS-P002 is made an
  explicit dependency (P002 owns water material, aggregate turbulence cue,
  reduced-motion still state). Educational labels, not SIMULATED-data claims:
  the semantics vocabulary stays reserved per Stage 2's simulation contract.
- **Stage 2 — ENV-VIS-STORY-001B Interactive Scenario Simulation:** a
  deterministic scenario model + isolated fixtures PRECEDE any visual effects;
  physical/process validity + domain-owner approval before numeric effects or
  water-quality projections; simulated values never blend into
  LIVE/LATEST/HISTORICAL or operational writes; provenance/units/timestamps/
  assumptions preserved; no uncontrolled background computation.
- **Stage 3 — ENV-VIS-STORY-001C Code-to-Video export (OPTIONAL):**
  deterministic MP4 production from the proven timeline/scene model (e.g.
  Remotion/FFmpeg — tool choice is a decision, not a dependency); batch/
  offline export preferred; no heavyweight render libs in the production web
  bundle without budget proof; explicit scenario/source labels + timestamps +
  captions + Thai legibility; safe handling of operational data — never
  present a scenario as observed operation; verify render reproducibility,
  aspect ratios, licensing, accessibility.

**Dependencies (dependency review recorded 2026-10-14, sharpened by a
read-only GPT-6 Sol Role A architecture critique):** DT-VIS-P001 ✓ merged;
DT-VIS-P003 ✓ COMPLETE (`96b59fb`, PR #115/#116 — callouts + evidence panel
for the aeration asset; a REUSE CANDIDATE, not a full-process composition
surface); UX-FLOW-P001 ✓ CLOSED (truthful DOM `/flow` story); process-topology
authority = `docs/ai/digital-twin/11-UTHAI-ACTIVATED-SLUDGE-PROCESS-KNOWLEDGE.md`
(process explanation vs simulation distinction is explicit there);
DT-VIS-P002 (aeration water/system motion language, BACKLOG) — complementary
quality input for 2D stage-sequence motion, NOT a hard blocker for structural
explanation; 001A excludes new in-tank water/equipment motion unless P002 is
made an explicit dependency. Safeguards: SIMULATED explicit;
unknown ≠ zero; latest ≠ live; no production writes; reduced-motion +
non-WebGL DOM fallback; 360/390/430 mobile widths; exact-SHA review per
risk floor. **Activation point: Stage 001A requires its own bounded design/
contract Work Order + NEW claim transition that is R3 cross-model REVIEWED
AND MERGED into `CURRENT-WORK` on main BEFORE any mutation** (per the
coordination claim gate); that WO must pin Track F (visual/Codex) vs Track Z
(logic/GLM) ownership, a single writer per shared file, and current cost
routing. **Stage 3 export safety (from Issue #110, restated): exported clips
carry explicit scenario/source labels, timestamps, captions and Thai
legibility; operational data is handled safely — an MP4 must never present a
scenario as an observed hospital operation; offline/batch export preferred.**
Existing priorities are not pre-empted.


### ENV-WWTP-3D-V3-FUTURE — animated full-process plant reference (ARCHIVED PROTOTYPE / NOT CLAIMED)

Owner request 2026-11-09: preserve the runnable HTML Three.js V3 concept and extracted React Three Fiber V3 source with raised basin walls, navigable isometric scene, animated educational water/flow arrows, Thai hover labels and sectional clipping as an optional later React Three Fiber enhancement. Archive and limitations: `docs/ai/digital-twin/prototypes/wwtp-animated-v3/README.md`. Future architecture/acceptance: `docs/ai/digital-twin/13-WWTP-3D-V3-FUTURE-ARCHITECTURE.md`; future Work Order: `docs/work-orders/ENV-WWTP-3D-V3-FUTURE.md`; resumption: `docs/ai/handoffs/ENV-WWTP-3D-V3-FUTURE.md`.

This is a **reference/backlog**, not a release/implementation claim. Integrate through existing Twin/Flow/P003 callouts; coordinate with P002 water-motion and ENV-VIS-STORY's separated process explanation/scenario contracts. As-built volume/elevation/route confirmation is pending: the process knowledge document records 50 and 15.42 m³ sketch annotations; older visual concepts mention different numbers. No operational telemetry, simulated values, automatic flow or per-equipment state can be inferred from visuals.

### ENV-WWTP-IMMERSIVE-25D — 2.5D Monitor redesign (DESIGN_ONLY / NOT_CLAIMED)

Owner direction recorded 2026-12-21: use pre-rendered isometric/cutaway visuals, synchronized DOM/SVG/Canvas 2D overlays, and a readable Monitor separate from data entry. This is the planned direction for the new 2.5D Monitor, not authorization to replace the current renderer or start coding. The archived Three.js V3 remains a historical reference.

- [Design and architecture](digital-twin/immersive-25d/01-DESIGN-ARCHITECTURE-IMMERSIVE-25D.md)
- [11-frame asset manifest](digital-twin/immersive-25d/02-ASSET-GENERATION-MANIFEST.md)
- [Primary redesign prompt (owner revision 2026-12-22)](digital-twin/immersive-25d/03-CODEX-ANTIGRAVITY-MASTER-PROMPT.md) — supersedes the earlier prompt; design only.

Next, only after explicit activation: verify the source contracts and prototype L0 → one zone using synthetic fixtures; then review wider assets, data entry and authorized integration as separate slices. No change to the current-work registry, source, assets or deployment in this roadmap update.

## M5 — External Environmental Intelligence

### ENV-INT-P001 - Source + provenance contract - CLOSED / MERGED

`ENV-INT-PROVENANCE-001` R2 exact head `ffbb740f6a5dd4ebf174150b130db11bc83625bc` was independently reviewed APPROVED and merged by expected-head guard as `b6256616216bc0b657fbcf15ff9a5dabde0f321a`; exact-main test/E2E/Pages succeeded. Canonical core now keeps availability, freshness and provenance orthogonal; fails closed on schema/value/time contradictions; and contains no provider/network/UI logic.

`ENV-INT-GISTDA-CORE-001` — DELIVERED via PR #80 (merged 2026-09-16 as `bf26cb52`, ancestor of main): deterministic GISTDA PM2.5 adapter core at `frontend/src/lib/env-int/gistda/` — fixture-driven, fail-closed, no UI, no network; WO reconciled 2026-10-14. License posture remains UNVERIFIED and public display/redistribution stays gated; hospital point queries stay gated by authoritative coordinates; heat/flood semantics remain RESEARCH_REQUIRED. The next M5 candidate is the ENV-HAZARD-001 initial bounded slice, which remains gated by the GISTDA license posture decision (D1) and authoritative hospital coordinates; any further provider implementation must remain source-contract gated.

Before map production work:

- inventory actual GISTDA entitlement/endpoints;
- research current TMD and ThaiWater/HII source options as applicable;
- define normalized observation/forecast/model/source contract;
- keep provider keys out of browser/Git/chat;
- preserve valid time, ingestion time, freshness, units and location.

### ENV-HAZARD-001 — Hazard Map vertical slice

Only after ENV-INT-P001.

Initial bounded map can start with the best-supported source family rather than pretending all PM2.5/heat/river/flood layers are production-ready simultaneously.

## M6 — Advanced relationship surfaces

### ENV-RESOURCE-001 — Resource Explorer

Hierarchical contribution view after breakdown data is reliable.

### ENV-NET-001 — System/Data Network

Dependency/lineage view after identifiers and source relationships are stable. It should expose interpretable relationships, not decorative graph complexity.

## M7 — Cross-surface integration and hardening

### ENV-SYSTEM-001

Goal: behave as one product rather than independent pages.

Test and harden:

- deep links between alert/operation → Twin/domain detail;
- KPI/trend → analytics/history;
- hazard status → map layer;
- flow/resource nodes → source/history;
- mobile field flows;
- auth/session/RLS states;
- stale/unknown/error/retry semantics;
- touch/keyboard/reduced-motion accessibility;
- failure recovery;
- performance/bundle/rendering budgets;
- security/PHI boundaries.

Run full real-user E2E and targeted deep-bug scenarios.

## M8 — Project completion audit / release checkpoint

### ENV-RELEASE-001

Create a fresh milestone audit branch from then-current `origin/main`, not the historical repo-health branch.

Completion audit must verify:

- all active roadmap WOs closed or explicitly deferred by user decision;
- SSoT/graph/architecture consistency;
- no stale ownership/branch claims;
- full applicable unit/integration/E2E gates;
- production deploy/smoke;
- security/privacy/data-honesty review;
- responsive/accessibility evidence;
- dependency/package/CI health;
- defect-memory regression coverage;
- prototype goal coverage without fabricated data semantics.

Only after this audit may the current major product milestone be called complete.

## Critical-path rule

The next eligible bounded slice is the first incomplete item whose dependencies are satisfied. Do not ask the user what to do next when this roadmap + CURRENT-WORK already provides an authorized next step, unless a product choice, irreversible trade-off, secret/access need, or ownership conflict requires user input.

## Definition of project “finished” for this roadmap

“Finished” does not mean every imaginable environmental feature exists. It means the current user-confirmed product goal is delivered to an auditable milestone:

- mobile operational recording works safely and responsively;
- command-center/dashboard experience substantially matches the confirmed north-star hierarchy;
- Digital Twin remains integrated and truthful;
- selected waste/carbon/flow/operations/hazard/resource/network surfaces are implemented only where data contracts support them;
- cross-surface workflow works as one product;
- all critical security/data-honesty/accessibility/reliability gates pass;
- production deployment is verified;
- remaining ideas are explicitly backlog/deferred rather than hidden incomplete work.
