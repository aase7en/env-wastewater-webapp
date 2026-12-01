# ENV-WASTE-CARBON-001 — Integrated Waste/Plastic/Carbon/T-VER View (Work Order, C1 slice)

Claim: `ENV-WASTE-CARBON-001-C1` (generation 1) · Status: DELIVERED / CLOSED — reconciled 2026-12-01 (implementation merged via PR #121 `2df0bcd`, second parent = D5-APPROVED reviewed head `245c29a`; closeout PR #122 `76eeff1`; claim CLOSED 2026-10-14; เดิม: IMPLEMENTING). Status reconciled 2026-12-01; this WO confers no execution authority.
D3 is SPLIT by track (AGENTS.md ownership): **D3a (Track Z = GLM-5.3 MAX)** implements `frontend/src/lib/sustainability/family-state.ts` to the frozen D2 unit contract (business logic/data contract work). **D3b (Track F = Codex CLI `gpt-6-sol` @ max)** implements the page/layout work — `SustainabilityPage.tsx`, `App.tsx` route wiring, `AppShell.tsx` nav entry — consuming family-state as a read-only import. Codex authorization: owner's 2026-10-14 steer (verbatim-in-substance: "ทำงานต่อที่ค้างให้จบ โดยใช้ JEV AI และ GPT6-Sol ช่วยในงานที่เหมาะสม" = finish the pending work, using GPT-6 Sol for the appropriate tasks; the only pending model-gated work on this Goal was THIS lane's D3b, and the gate ask named exactly a Codex model for it). GLM-5.3 MAX also retains claim coordination, D1 contracts, D2 RED-first tests, D4 integration.
Base main at transition authoring: `4e65bc1d5b92f35b5f3e8434969cc02546ed9556`

## Objective

Deliver the parent roadmap node's first bounded slice (M3): a truthful
**integrated sustainability view** presenting waste categories, emissions by
source family, and T-VER **evidence readiness** — built strictly on the
delivered 001A contracts. Grounding dependency (satisfied): the A–K
requirement-gate inventory in `docs/work-orders/ENV-WASTE-CARBON-001A.md`
(5 source families; ONLY electricity contributes rows today — 907; fuel/
garden/garbage/chemical are 0-row; plastic detail exists only as
GARBAGE-CORE-001 `segregation_type` semantics).

## Binding data-honesty contracts (from A–K + the delivered 001A rollup)

- Present each of the 5 source families with its truthful state: CONTRIBUTING
  (electricity, with rollup numbers via the existing `useCarbonRollup`
  contract) or **UNAVAILABLE/ไม่มีข้อมูล** (0-row families — never 0.000).
- `hasUnavailableContribution`/`unavailableSources` semantics reused
  read-only; no new aggregation, no new inference, no invented factors.
- **T-VER: evidence-readiness framing ONLY** — describe which documented
  inputs exist vs absent (e.g., waste composition, factor provenance); NEVER
  render eligibility, status, credit estimates, or registration progress.
  Missing evidence stays explicitly UNAVAILABLE.
- Waste categories: only the GARBAGE-CORE-001 canonical segregation semantics;
  no plastic-weight estimates beyond recorded data.
- **Plastic = ABSENT/UNAVAILABLE, explicitly.** Per the delivered 001A
  contract (A–K; waste_recyclable must never be relabeled as plastic), NO
  plastic category/mass/unit/factor/mapping exists anywhere. The view must
  render Plastic as ไม่มีข้อมูล/ABSENT and D2 RED tests must pin that state;
  relabeling any segregation value as "plastic" is a defect.
- LIVE/LATEST/HISTORICAL/SIMULATED/STALE/UNAVAILABLE badges where a temporal
  claim is made; color secondary. Thai labels; พ.ศ. dates; unknown ≠ zero.

## Scope (mutable, exactly — identical to the registry claim entry)

- `frontend/src/pages/SustainabilityPage.tsx` (new; route `/sustainability`)
- `frontend/src/lib/sustainability/**` (new; read-only contract over existing rollup/garbage data)
- `frontend/src/App.tsx` (route wiring only) · `frontend/src/components/layout/AppShell.tsx` (nav entry for `/sustainability` only — NAV lives there; no other shell changes)
- `frontend/tests/e2e/sustainability.spec.ts` (new)
- `docs/work-orders/ENV-WASTE-CARBON-001.md` (this file), `docs/ai/handoffs/ENV-WASTE-CARBON-001-GLM.md`

Forbidden: everything else — notably carbon-rollup lib/tests (READ-ONLY
dependency), GarbagePage/GARBAGE-CORE semantics, Operations/Building/Twin
surfaces, `docs/ai/CURRENT-WORK.md`, guard/autonomy scripts, `data/**`, `.env`.

## Owner split & D3 gate

- GLM-5.3 MAX: D1 (pin the exact nav/route file + contract shapes), D2
  RED-first tests, D4 integration battery, handoff receipts.
- **D3b model AUTHORIZED (2026-10-14, owner steer, recorded in-substance
  above): Codex CLI `gpt-6-sol` @ max — Track-F only** (page/layout/route/
  nav; `family-state.ts` stays Track Z/GLM per AGENTS.md). Admission: gpt-6-sol
  admitted and exercised end-to-end on DT-VIS-P003 D3 (PR #114/#115);
  gpt-6.1-sol stays unprobed on its unchanged entitlement-blocked fingerprint;
  gpt-5.6-sol remains R3-REVIEW-ONLY. If the dispatch itself returns a
  provider admission error, park the claim in registry `BLOCKED` with the
  typed model-admission blocker — no silent fallback. **JEV note (honest):**
  the owner's steer also named JEV AI as a helper; JEV is currently
  `UNAVAILABLE` per the fleet router (no supported live route) — advisory
  input is therefore not consumed for this lane; deterministic + GLM
  reasoning covers routing; no provider-probing loop.
- Per-file single writers: D3a — GLM is the sole writer of
  `frontend/src/lib/sustainability/**`; D3b — Codex is the temporary sole
  writer of `SustainabilityPage.tsx` + `App.tsx` + `AppShell.tsx` ONLY
  (GLM touches no file during the D3b dispatch and resumes at the recorded
  D3b→D4 handoff); docs files stay with GLM throughout.

## Dispatch-exception risk record

Autonomous production dispatch remains `BOOTSTRAP_CONTROL` / `AUTONOMY_NOT_READY`
/ `ENFORCEMENT_NOT_ACTIVE` (truthful). Lane proceeds under the owner-authorized
continuation steer (2026-10-12: continue the roadmap on non-Building lanes).
Admission evidence policy: once per materially changed fingerprint; recorded
2026-10-12 evidence: gpt-6.1-sol → HTTP 400 entitlement; gpt-5.6-sol admitted
(R3-review-only). Compensating controls: RED-first tests; full battery
(tsc/oxlint/vitest/playwright — twin/e2e needs the ref-matching dev-server
URL per the P003 D4 lesson); fresh-context independent exact-SHA review;
expected-head merge; post-main CI/deploy + deployed-marker check; bounded
registry scope.

## D-plan

D1 — GLM: pin the exact nav/route file, the read-only data contracts
(rollup hook + garbage segregation + emission-factor provenance fields), and
the truth-table for family states + T-VER readiness items.
D2 — GLM: RED-first tests (unit contract + Playwright: family states, ไม่มีข้อมูล
never 0.000, T-VER readiness list without eligibility, badges, a11y 44px,
360px no-overflow).
D3a — GLM implements `family-state.ts` to the frozen unit contract (RED→green).
D3b — Codex CLI `gpt-6-sol` @ max implements the page/route/nav on top (sole writer of those three files only).
D4 — GLM battery + receipts. D5 — fresh independent review (GLM if Codex
implements; cross-model vs author; never author-and-approve). D6 — expected-
head merge, post-main CI/deploy/smoke, board/roadmap status update, closeout
transition.

## Acceptance

- The page truthfully answers "คาร์บอน/ขยะอะไรบ้างที่มีข้อมูลจริง" with 1
  contributing family + 4 explicit UNAVAILABLE states; T-VER section is
  readiness-only; **Plastic renders ABSENT/ไม่มีข้อมูล (pinned by RED tests;
  no segregation value relabeled as plastic)**; all numbers trace to delivered
  contracts; no horizontal
  overflow at 360px; a11y floors met; all RED tests green at the reviewed head.
