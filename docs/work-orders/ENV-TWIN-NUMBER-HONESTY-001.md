# WO — ENV-TWIN-NUMBER-HONESTY-001 — strict finite-decimal parser in the Twin dashboard adapter

Status: **PROPOSED_NOT_CLAIMED (local docs-only claim transition draft).** This working tree is NOT committed and NOT merged; the canonical claim does not exist until independent QA reviews this claim-only draft, the docs-only transition is merged to main, and the registry is re-read at the merge SHA. No product source may be edited before that merge.

- task_id `ENV-TWIN-NUMBER-HONESTY-001` (unique — 0 prior ENV-TWIN-NUMBER-HONESTY-001* entries in the registry at `181f975`)
- claim_id `ENV-TWIN-NUMBER-HONESTY-001-C1`, generation 1
- actual writer / holder: opaque holder `openbot-env-twin-number-honesty-001-g1-primary`; model `deepseek/deepseek-v4.1-flash-1214`; actual private identity/path kept in the writer's local private receipt (not published in this public repo); authenticated GitHub read-only verification recorded there
- authorized private isolated worktree: relative/opaque guard-compatible label `_worktrees/env-twin-number-honesty-001` (mapping to the owner-approved private agent workspace is in the local private receipt; no permission expansion; repo source is not placed in a group-shared folder)
- branch `fix/env-twin-number-honesty-001`, created locally in that clone from base `181f975c4df89f95e551cf0aee20ce4e7dadb3a8`; remote branch absent at verification time; no push
- base_sha `181f975c4df89f95e551cf0aee20ce4e7dadb3a8` (= current origin/main tip verified via authenticated read-only GitHub API and `git ls-remote`; local stale checkout `4740d1f` is NOT the baseline)
- OCC fence to re-pin in the docs-only transition: `expected_policy_revision = 181f975c4df89f95e551cf0aee20ce4e7dadb3a8` / `expected_registry_hash = cd7c43a4d8155787b4edcb2b65c10f5cc114d1514e3e5ef61f4656f9e804f4db` (guard `registry_hash`, sha256 of the exact canonical registry block AT base, `scripts/env_coordination_guard.py:454-456`)
- registry at base: 55 claims — 53 CLOSED, 2 CLAIMED (`ENV-BUILDING-REPAIR-001-C1`, `ENV-SUNDAYMCP-ROUTING-001-C1`); both active claims are scope-disjoint from the two allowed code files; no `ENV-TWIN-NUMBER-HONESTY-001` entry exists at base

## 0. Authorization basis

1. **Actual owner approval** for the proposed adapter + test scope only, preserved from the corrected draft at 15:36: exact two files `frontend/src/lib/twin/dashboard-adapter.ts` and `frontend/src/lib/twin/dashboard-adapter.test.ts`, strict finite-decimal parser only. No repeat approval is requested for this existing parser proposal.
2. **Root assignment (same Master Workflow):** Software Engineer is free after finishing the Rust lane; prepare one private isolated clone in the existing authorized agent-owned workspace, reverify base/OCC/branch absence, and prepare this local docs-only claim transition proposal binding the opaque public holder/worktree label (actual private mapping in local receipt).
3. **Scope and honesty guardrails:** synthetic/public and fixture-only evidence; no live DB/data/PHI; no paid routes; no production thresholds; no topology; no permission changes; one writer after canonical claim; implementer never merges.

## 1. Code scope — exact allowlist

Only these two files are mutable by the code grant:

1. `frontend/src/lib/twin/dashboard-adapter.ts` — base blob sha256 `bd5bb964960b41055336f56a2861cc055d5bd0ed3be3cb902aabf0f3e1615033`
2. `frontend/src/lib/twin/dashboard-adapter.test.ts` — base blob sha256 `90d4b715c5b82444260198925a864de0971c8ae149d7840b5bfe46380a0754a9`

Both base files are byte-identical between `181f975` and local `4740d1f`, but every claim and test evidence must use `181f975` as the base.

## 2. Parser contract — strict finite decimal only

Accepted grammar (preserved verbatim from the approved proposal/corrected draft):

1. Trim the input string.
2. Match `^[+-]?(?:[0-9]+(?:\.[0-9]*)?|\.[0-9]+)(?:[eE][+-]?[0-9]+)?$`.
3. Convert with `Number(...)`.
4. Accept only when `Number.isFinite(...)` is true.

- **Accepted examples:** finite decimal forms including `0`, `432`, `-0.5`, `1.`, `.5`, `+1.25E-2`, `1e3`, `-0.5e+2` (finite decimal exponent notation is part of the original 32/32 isolated assertions and must NOT be forbidden).
- **Rejected:** blank/empty/whitespace-only, hex/bin/oct literals (`0x10`, `0b10`, `0o7`), `NaN`, `Infinity`/`-Infinity`, overflow such as `1e309`, and junk such as `12abc` or surrounding text; non-finite results never pass.
- **Baseline proof:** preserve the existing isolated parser proof reported as 32/32 candidate assertions; it is NOT a repository Vitest PASS. Repository Vitest has not been run for this lane yet.
- **Missing/invalid values:** keep honest `null`/unavailable behavior; never substitute `0` for unknown or invalid values.

## 3. Non-goals / forbidden scope (hard stops)

- No change to `DashboardRow` or `TwinMetric` semantics; no edits to `frontend/src/lib/types.ts` or `frontend/src/lib/twin/types.ts`.
- No row-wide `sensorHealthy` / `observedAt` additions and no four-state health/freshness contract in this lane; that is a separate design backlog item. A manual daily snapshot is NOT a real sensor reading.
- No topology invention or physical asset changes; approved physical topology remains unknown unless an actual authorized source is supplied.
- No DB, Supabase migrations/RLS/functions/data, no live DB or PHI, no production thresholds or production changes, no paid routes.
- Sibling Twin files (`frontend/src/lib/twin/types.ts`, `demo-state.ts`, `selectors.ts`, `store.ts`, `webgl.ts`) stay byte-untouched.
- `docs/ai/CURRENT-WORK.md`, `docs/work-orders/ENV-TWIN-NUMBER-HONESTY-001.md`, `docs/ai/handoffs/ENV-TWIN-NUMBER-HONESTY-001.md`, `docs/ai/HANDOFF.md`, `supabase/**`, `data/**`, `scripts/**`, `.github/**`, `.env` are outside the code grant (reviewed separately as the docs-only control transition).

## 4. Required gates

| Gate | Required evidence at the same exact SHA |
|---|---|
| Claim admission | This local docs-only draft is independently QA-reviewed for scope/identity; docs-only claim transition merged to authoritative main; writer re-reads main claim generation 1 and base `181f975`; worktree/branch confirmed as above; scope JSON-diff is exactly one new claim + fence re-pin |
| D2 RED | Commit containing ONLY the new strict finite-decimal tests in `dashboard-adapter.test.ts`; tests fail truthfully against the pre-fix parser behavior; record exact command, exit status, failure list, counts, and the preserved 32/32 isolated baseline; no product fix in the RED commit |
| D3 GREEN | Minimal parser fix in `dashboard-adapter.ts` only; diff limited to the exact two allowed files; finite decimal exponent accepted per §2; rejected classes covered by tests |
| D4 battery | Focused parser tests + repository Vitest run at the frozen SHA with real counts; `tsc`, lint, build, and `git diff --check` recorded with exit statuses; confirm no `DashboardRow`/`TwinMetric`/topology/DB/production-threshold change |
| D5 review | Fresh independent exact-SHA reviewer (not the implementation author; R2 floor fresh GLM-5.3 MAX context, cross-model R3 where admitted); implementer stops at REVIEW_REQUESTED and never merges; any new commit after review requires fresh evidence and review |

No fake PASS: until D4 actually runs, the adapter remains a candidate and only the historical isolated 32/32 assertion report may be cited as unverified candidate evidence.

## 5. Rollback

- Code: revert the two-file implementation commit; no schema, DB, data, or production rollback is required.
- Docs: revert this docs-only claim transition commit (removes the new claim and the fence re-pin, restoring the prior registry).
- No branch push, main write, PR creation, or merge is performed by the writer without the separate review/merge gate.
