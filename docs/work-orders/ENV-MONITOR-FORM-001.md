# ENV-MONITOR-FORM-001 — Monitoring and daily wastewater record UX

**Status: DESIGNING / PROPOSAL ONLY — NOT CLAIMED.**  
Owner-requested design and workflow improvement; this document is a coordination proposal, not canonical dispatch authority or product acceptance. No implementation claim/holder, worktree, model admission, generation, merge, or deployment is asserted.

## Objective

A Thai-first mobile-friendly monitoring view connected through a clear AppSheet-inspired daily data-entry workflow: overview → daily log → validation/review → simulated save → updated monitoring → edit an existing record. Desktop supports structured monitoring. Start with a standalone design proof using only fictional data; later adapt the accepted design to the existing application rather than replacing its data layer.

## Actual source contract (read-only review)

Baseline main: `936aa67d2631663ab53928b950872df6d8c0837d`. Existing authenticated routes include dashboard, daily form/create/edit, readings, operations, equipment, trends and reports. `frontend/src/pages/DailyFormPage.tsx` (blob `271d3f845c2fb8dfe88e195feafdaad9f65cd906`) already handles form parity, defaults, null conversion and mutations; `frontend/src/pages/DashboardPage.tsx` (blob `13929a83aba2837f5a03e38495997736a5ed8c73`) already presents latest-date records and trends. `frontend/src/lib/types.ts` and `frontend/src/lib/form-parity.ts` are schema/field references. Revalidate each pin before later implementation.

- Daily equipment observations distinguish recorded normal, recorded fault, and unrecorded/unknown. A normal observation is not proof that equipment is currently running.
- Preserve blank versus numeric zero, timestamps, source/freshness, and historical versus current observation.
- Quality fields include DO at three sites, TDS at two, pH, temperature, SV30 and free chlorine. Other groups cover screens, paired wastewater/aeration/sludge/chlorine equipment, meters/volume/power, chemical usage/ratio, excess sludge, abnormal reason and notes subject to the actual form contract.
- Shared sludge pumps support manually selected routes; do not infer actual valve position, flow direction, simultaneous routes, or live process/actuator status from the daily checklist.
- The existing application owns persistence, validation, permissions and the create-only chlorine-stock side effect. Do not duplicate those semantics in a future integration and do not imitate an actual stock deduction or write in the standalone proof.
- Existing open Draft PR #85 (editable synthetic preview) remains separate; do not duplicate or amend its implementation. Existing three canonical claims are outside the proposed new documentation files and remain unchanged.

## Proposed design-proof deliverable (future scope, not authorized here)

Only after the applicable reviewed work-order/claim transition is effective on canonical main, verify actual sole holder, isolated branch/worktree, exact base and scope before creating:
- `docs/ai/design/prototypes/env-monitor-form-v1/index.html`: standalone interactive synthetic preview
- `docs/ai/design/prototypes/env-monitor-form-v1/README.md`: semantics, run instructions, limitations
- `docs/ai/design/prototypes/env-monitor-form-v1/qa.md`: exact revision, real checks, limitations, evidence

Proposed implementation branch: `codex/env-monitor-form-001`. No changes to frontend application routes, backend, database, CI, existing digital-twin assets, production configuration, live AppSheet, or existing owners. The present proposal branch only adds this work-order document; it does not authorize the implementation files or reserve any claim identifier.

## Acceptance criteria

1. Mobile-first monitoring: clear today action, latest record/freshness, daily evidence vs historical trend, paired equipment text+icon statuses and unknown state distinct from fault or zero. No unverified live status, compliance thresholds, real plant control or clinical/operational recommendations.
2. Daily form: progressive grouped quality/equipment/quantities/notes, appropriate units and labels, review/back preserves values, invalid numeric/date messaging, blank maps to null and zero remains valid, no invented production requirements or field precision. Show equipment observations only as recorded normal/fault/unknown.
3. Synthetic round-trip: create fictional record, review/confirm, update mock monitoring/history, edit same record without a duplicate, filter by date, preserve dirty state or explicit cancel. No real persistence, backend calls, storage keys, personal records, production data, or false offline-sync claim. Explicit demo banner and safe reset only.
4. Responsive and accessible: test 320/360/390/430/768/1440 viewports where supported, no horizontal clipping, clear Thai typography, 44px touch targets, keyboard/focus and reduced motion, WCAG AA contrast. Actual browser QA and screenshots where available; report NOT_RUN when unavailable.
5. Exact scoped diff, no external dependencies/requests/credential material, independent review of source/data honesty/privacy and exact head evidence. Deliver a Draft PR for review, not production. Existing CI may run, but no merge, release/tag or deploy authorized by this proposal.
6. Actual application integration requires separate admitted scope and data-contract review, reuse of existing form mutation path and tests, before any production decision.

## Admission and handoff

Preserve canonical `docs/ai/CURRENT-WORK.md`, existing claims, protected branches and pending work. Work-order/claim candidates confer no authority until independently reviewed and accepted through the repository's applicable control transition. Re-read current main, establish actual unique executor identity/worktree/branch/model and exact allowlist, reconcile policy revision and registry hash/generation with the current guard, independently review exact SHA and verify canonical readback before repository implementation. Stop on state drift, overlapping ownership or gate denial. Do not bypass or auto-merge.

A standalone synthetic design exercise may proceed outside the repository while admission is prepared. Its artifact is not a deployed feature or canonical worktree. Only independently checked, admitted, clean source is eligible for later GitHub handoff.
