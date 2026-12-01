# ENV-MOBILE-001B — DailyForm Verification and Regression Evidence

Status: DELIVERED / CLOSED — GLM-5.3 verification COMPLETE / PUSHED (2026-08-28; evidence in `docs/ai/handoffs/ENV-MOBILE-001B-GLM53.md`, written while PR #40 was still open); the verified mobile-001 implementation later merged as PR #40 `74675a53` (ancestor of main); its E2E spec retained as read-only historical regression evidence. Status reconciled 2026-12-01; this WO confers no execution authority.
Model tier: GPT-5.6 Sol MAX (GLM-5.3 limit fallback)
Owner: GPT-5.6 Sol MAX
Coordinator: GPT-5.6 Sol Ultra current session; final independent exact-diff reviewer/merge owner must be a fresh reviewer context after this lane
Execution order: SECOND; dependency satisfied by pushed checkpoint `74550da24af09a5afe506d2c269de89cb6392092`.
Fallback continuity: the user authorized GPT Sol MAX to continue while GLM-5.3 is rate-limited. Preserve and resume the existing uncommitted `daily-form-mobile.spec.ts` partial; do not discard or rewrite it from baseline.

## Objective

Add deterministic regression coverage and an exact evidence packet for the remediated ENV-MOBILE-001 behavior. This is a bounded verification task: do not redesign or edit production code.

## Repository contract

- Repository/worktree: `A:\GitHub\envww-mobile-001`
- Branch: `feat/env-mobile-001`
- PR: #40
- Parent work order: `docs/work-orders/ENV-MOBILE-001.md`
- Dependency: `74550da24af09a5afe506d2c269de89cb6392092` (pushed ENV-MOBILE-001A production checkpoint; must be an ancestor of HEAD before GLM mutation)

Before mutation, read the mandatory repository entry/SSoT sequence plus `MIGRATION.md` section `ACTIVE — Two-track parallel work`, fetch `origin/main`, verify exact repo/remote/branch/HEAD/dirty state/ownership, verify the dependency commit is an ancestor of HEAD, confirm the coordinator changed the `ENV-MOBILE-001B` claim row from RESERVED/BLOCKED to ACTIVE, confirm no competing file claim exists, and state `SAFE_TO_MUTATE = YES`. Treat unknown `.serena/` content as protected. Do not reset, clean, delete, move, or stash it.

## Owned files

May edit only:

- `frontend/tests/e2e/daily-form-mobile.spec.ts`
- `docs/work-orders/ENV-MOBILE-001B-GLM53-VERIFICATION.md` for lane status only
- `docs/ai/handoffs/ENV-MOBILE-001B-GLM53.md`
- `MIGRATION.md` only to mark the existing `ENV-MOBILE-001B` claim row complete

Production files, shared SSoT, workflow files, and the Sol MAX handoff are read-only.

## Reference patterns

- Existing mobile spec: `frontend/tests/e2e/daily-form-mobile.spec.ts`
- Edit hydration/network mocking: `frontend/tests/e2e/daily-form-dirty.spec.ts`
- Authenticated fixture: `frontend/tests/e2e/fixtures.ts`
- Playwright configuration: `frontend/playwright.config.ts`
- UX acceptance: parent work order and `docs/ai/design/ENV-PRODUCT-EXPERIENCE-GOAL.md`

Reuse existing deterministic fixtures and selectors. Do not add dependencies or invent production data.

## Required regression coverage

Keep the current useful assertions and add the smallest maintainable coverage that proves:

1. 360 px and 430 px phone layouts have no page overflow, dense measurement controls are one-column, and the final field/actions remain reachable.
2. A tablet viewport such as 768×1024 and desktop 1024 px preserve useful two-column density without action-bar regression.
3. Every visible QuickChip has a measured bounding box of at least 44×44 CSS px.
4. At least one configured mobile/touch context exercises the real tap path; do not label Desktop Chrome with a resized viewport as touch evidence.
5. Keyboard users can reach and activate representative QuickChip/form actions, with visible/focusable validation feedback.
6. Submitting abnormal operation without a cause exposes/announces actionable validation context and preserves values already entered across accordions.
7. Deterministic create/save failure on the first request:
   - displays an accessible error;
   - keeps entered values;
   - permits retry;
   - succeeds on a second mocked request.
8. The abnormal-cause success path actually invokes the existing repair-request boundary; capture/assert the request instead of merely returning a mock response.
9. Edit mode at phone width keeps update/cancel/delete actions usable, non-overlapping, and outside final-field content.
10. ModuleDock remains tappable at rest, while form actions do not sit above or receive input through the dock sheet/scrim.
11. Capture deterministic screenshots for the representative 360, 430, and tablet states when the repository workflow supports it; record paths and what each image proves in the lane handoff.

If a required assertion exposes a production defect, record the reproducer and STOP at `PRODUCTION_REMEDIATION_REQUIRED`; do not edit production code.

## Full verification

Run and record:

- focused `daily-form-mobile.spec.ts`;
- relevant existing `daily-form-dirty.spec.ts` coverage;
- full Playwright;
- `npm test -- --run`;
- `npm run build`;
- `npm run lint`;
- `git diff --check`;
- GitHub PR checks after push, including the exact checked-out commit/ref from logs.

If local Supabase variables are missing, use only the repository's documented non-secret test profile or rely on remote CI and classify the local attempt as `ENVIRONMENT_FAILURE`. Never print or persist secrets.

## Evidence packet

Update `docs/ai/handoffs/ENV-MOBILE-001B-GLM53.md` with:

- dependency commit and final exact HEAD;
- changed paths;
- viewport/device matrix and whether each is viewport-only or real touch emulation;
- RED/GREEN evidence for each new regression;
- command/results/warnings;
- screenshot paths;
- actual PR head/base/mergeability/check runs and the commit/ref checked out by CI;
- residual risks;
- one next action: independent Sol Ultra exact-SHA re-review.

## Completion and stop gate

1. Set this lane to `RE-REVIEW_REQUESTED` only if every applicable gate passes; otherwise use `PRODUCTION_REMEDIATION_REQUIRED` or `BLOCKED` with exact evidence. Mark only the `ENV-MOBILE-001B` claim row complete when the lane is no longer mutable.
2. Before commit, fetch and use `git pull --ff-only`; if it cannot fast-forward, stop and report instead of rewriting history. Commit only owned files using `chunk(ENV-MOBILE-001B): <summary>` and push the existing branch.
3. STOP. Do not edit production/shared SSoT/workflows, approve, merge, deploy, close ENV-MOBILE-001, or start another ROADMAP item.
