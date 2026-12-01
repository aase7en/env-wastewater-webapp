# ENV-COORD-002 — Coordination Guard core + deterministic tests

Status: DELIVERED / CLOSED (2026-10-06, owner-authorized C1 release — the claim-CLOSING transition) — guard implementation PR #84 merged `94c1a8f9`; C1 recovery hold recorded via PR #89 (`839ff34185dff675a7bfd4adf6350d6b2c1e4eaa`); C1 released and CLOSED by the owner decision (AUTHORIZE_C1_RELEASE_WITH_DURABLE_LOSS_RISK_RECORD) in PR #97 merged `8899636` — the registry diff of that merge flips this claim RECOVERY_HOLD→CLOSED; the same transition (titled for the water-watch claim registration it also carried) delivered the release at commit `245979a` (durable risk record `docs/work-orders/ENV-COORD-002-C1-RELEASE-RISK-RECORD.md`). PR #100 (`08c08ebf`) closed OTHER claims (ENV-AUTONOMY-002-C1 + ENV-WATER-WATCH-001-R1), not this one. Status reconciled 2026-12-01; this WO confers no execution authority.
Risk: HIGH (project-control bootstrap)
Owner / implementation model: GLM-5.3 MAX via ZCode
Coordinator / integration owner: GPT-5.6 Sol
Independent bootstrap-claim reviewer: GLM-5.3 Flash or another fresh non-authoring reviewer
Repository: `aase7en/env-wastewater-webapp`
Planned implementation worktree: `A:\\GitHub\\envww-coord-002`
Planned implementation branch: `feat/env-coord-002`
Bootstrap claim proposal branch: `docs/env-coord-002-claim`
Policy base: `origin/main@6360e149f42c419a8d7f878f28fc439e0ef1f6cc`
Claim ID: `ENV-COORD-002-C1`
Claim generation: `1`
Execution holder ID: `zcode-env-coord-002-g1-primary`
Enforcement mode: `BOOTSTRAP_CONTROL`
Lane handoff/result destination: `docs/ai/handoffs/ENV-COORD-002-GLM.md`
Last updated: 2026-09-20

## Parent architecture

Approved exact architecture candidate:
`docs/ai/architecture/ENV-COORDINATION-GUARD.md`

Independent Astra approval was bound to exact SHA
`e5f6a419aa226151788763970e8c008f48d4a28d`, merged by PR #82 as
`6360e149f42c419a8d7f878f28fc439e0ef1f6cc`.

Architecture state remains `BOOTSTRAP_CONTROL`; GitHub `main` is not yet
protected and repository rulesets remain absent. This implementation MUST NOT
claim `ENFORCING`.

## Objective

Implement the pure deterministic Coordination Guard core and registry parser
that later CI/hook adapters will call. Close the architecture-to-code gap with
regression-first tests for authority, claim fencing, scope semantics, lifecycle
ordering, admission/quiescence, and fail-closed behavior.

This slice does **not** install hooks, modify GitHub branch/ruleset policy, or
activate production feature lanes.

## Model-fit decision

GLM-5.3 MAX is selected for the implementation lane because this work is a
bounded long-running coding/test/state-machine task. GPT-5.6 Sol retains
architecture/integration/review ownership. Astra is not justified for routine
implementation; it is reserved for scarce adversarial/final review if a new
material architecture ambiguity appears.

## Authoritative sources

Read in this order:

1. `AGENTS.md`
2. `docs/ai/CURRENT-WORK.md` active registry/frontier
3. this Work Order
4. `docs/ai/architecture/ENV-COORDINATION-GUARD.md`
5. `docs/agent-handoff/AI_COLLABORATION_PROTOCOL.md` relevant ownership/review sections
6. `docs/ai/handoffs/ENV-COORD-002-GLM.md`
7. actual Git/worktree/remote/PR state

Do not use chat memory as authority.

## Claim / bootstrap gate

Implementation may start only after this bootstrap claim transition reaches
authoritative `main` through exact-SHA independent review and human-authorized
merge.

At implementation start, verify the authoritative registry still contains:

- task `ENV-COORD-002`;
- claim `ENV-COORD-002-C1`;
- generation `1`;
- execution holder `zcode-env-coord-002-g1-primary`;
- branch `feat/env-coord-002`;
- the exact mutable/forbidden scope below.

If any field differs: `SAFE_TO_MUTATE = NO`.

## Mutable scope

Only:

- `scripts/env_coordination_guard.py`
- `scripts/test_env_coordination_guard.py`
- `docs/work-orders/ENV-COORD-002.md`
- `docs/ai/handoffs/ENV-COORD-002-GLM.md`

No other file is mutable in generation 1.

## Forbidden scope

Explicitly forbidden:

- `docs/ai/CURRENT-WORK.md`
- `docs/ai/HANDOFF.md`
- `docs/ai/architecture/ENV-COORDINATION-GUARD.md`
- `AGENTS.md`
- `.github/**`
- `.claude/**`
- `frontend/**`
- `supabase/**`
- `data/**`
- credentials/env files
- PR #80 GISTDA scope
- PR #75 Building scope
- ENV-OPS-001A production implementation
- GitHub branch protection/rulesets/settings

Forbidden scope wins over any lane-local wording.

## Implementation boundary

Use Python 3.11+ and standard library unless a dependency is demonstrably
necessary and separately authorized.

The core should be deterministic and side-effect-minimal. Prefer pure functions
and explicit data structures. Shell/Git interrogation must be isolated behind
testable seams.

Required core capabilities for this slice:

1. parse the canonical `COORDINATION-REGISTRY v1` block from trusted text;
2. validate required schema/claim fields and reject ambiguity/duplicates;
3. carry `policy_revision`, `registry_hash`, `claim_id`,
   `claim_generation`, `execution_holder_id`;
4. canonicalize repository paths per approved cross-platform rules;
5. implement exact-file/subtree scope membership and overlap;
6. enforce forbidden-scope precedence;
7. evaluate add/delete/rename endpoints deterministically;
8. model lifecycle event ordering with `GENESIS`, stable event IDs,
   monotonic sequence and predecessor checks;
9. model one live execution holder per generation;
10. model mutation admission gate / active admissions;
11. model `QUIESCING -> QUIESCENCE_ATTESTATION -> TRANSFER_READY` and reject
    transfer while any admission/unknown external outcome remains;
12. represent fail-closed reason codes rather than returning ambiguous booleans;
13. expose a small CLI sufficient for deterministic local inspection/tests,
    initially `status`, `scope-check`, and pure-state validation commands.

Do not implement server CI enforcement or platform hooks in this slice.

## Non-blocking Astra implementation refinements to encode

The approved architecture review requested explicit implementation behavior for:

1. **quiescence publisher ownership** — after the current execution holder
   atomically closes its admission gate, that same holder/runtime adapter owns
   publication of quiescence evidence while the gate remains closed. The
   coordinator validates but does not manufacture worker quiescence. If the
   holder cannot publish, transfer remains blocked / recovery-held.
2. admission creation racing with gate closure;
3. lost/replayed quiescence publication or coordinator interruption before
   transfer;
4. timed-out invocation whose child process remains alive remains undrained.

These are implementation refinements, not permission to alter the approved
architecture semantics.

## Required RED tests before implementation

At minimum encode deterministic failing tests for:

- malformed/duplicate registry;
- candidate Work Order cannot widen trusted claim scope;
- stale claim generation rejected;
- second execution holder rejected for same generation;
- admission creation racing with gate close yields exactly one allowed ordering:
  admitted-before-close remains tracked, or close wins and admission fails;
- transfer rejected while `active_admissions > 0`;
- timed-out parent with live child remains undrained;
- lost/replayed quiescence evidence is idempotent or rejected by event identity;
- coordinator interruption before transfer leaves generation unchanged;
- first GoalStart accepts `GENESIS`;
- later GoalStart rejects unterminated predecessor;
- duplicate/out-of-order lifecycle events rejected;
- forbidden scope overrides allowed scope;
- Windows case alias cannot bypass scope;
- rename evaluates source and destination;
- in-root symlink/junction resolved target in another lane is unauthorized;
- outside-root link target denied;
- independent disjoint scopes do not false-collide.

## Acceptance

1. Required focused tests pass with exact counts recorded.
2. `python scripts/test_env_coordination_guard.py` passes.
3. Existing Python script tests relevant to repo test workflow remain green.
4. `git diff --check` passes.
5. Remote diff contains only the four mutable paths.
6. No secret/raw operational data is read/persisted.
7. No GitHub/server/hook/frontend/schema mutation.
8. Core never reports `ENFORCING`; bootstrap state remains explicit.
9. Quiescence evidence cannot be fabricated by coordinator when holder evidence
   is missing.
10. Any unresolved architecture ambiguity stops at `DECISION_REQUIRED` rather
    than being invented in code.

## Verification

Implementation owner records:

- RED command + failures/count;
- GREEN focused command + counts;
- relevant full Python script test command + counts;
- `git diff --check`;
- exact changed files;
- exact pushed SHA;
- remote PR URL/head;
- limitations and any non-blocking follow-up.

Coordinator independently inspects actual diff/SHA/tests and obtains fresh
independent review before merge.

### Implementation-owner evidence — ENV-COORD-002-C1 / 2026-09-07

Executed by holder `zcode-env-coord-002-g1-primary` (GLM-5.3 MAX / ZCode) in
worktree `A:\GitHub\envww-coord-002` on branch `feat/env-coord-002`, from
main `7d4e6b52c616ff15f86e399a085ef16477d38ef8` (bootstrap claim merged;
claim `base_sha` `6360e149…` verified as ancestor).

- RED (against signature-stub with `NotImplementedError` bodies):
  `python scripts/test_env_coordination_guard.py` →
  `Ran 128 tests … FAILED (failures=7, errors=131)` — 0 passing
  (errors include subTest expansion).
- GREEN focused: `python scripts/test_env_coordination_guard.py` →
  `Ran 128 tests … OK` (128/128). Pytest equivalence:
  `python -m pytest scripts/test_env_coordination_guard.py -q` →
  `128 passed, 12 subtests passed`.
- Relevant full Python script tests (CI `scripts` job set + adjacent
  suites, same worktree): `test_workflow_action_runtimes.py` OK;
  `check_workflow_action_runtimes.py` PASS (5 workflow files);
  `test_split_sql.py` all passed; `test_ci_alert_payload.py` 33 passed.
  `test_oauth4_rls_probe.py` not runnable in this environment
  (credential-gated Supabase probe, not in the CI scripts job; untouched
  by this diff).
- `git diff --check` → PASS (exit 0).
- Exact changed files: the four mutable paths of this claim; no other
  tracked path modified; `.serena/` left untracked/unstaged.
- Exact pushed SHA / PR URL: frozen in the lane handoff result block
  (self-SHA is not written into its own commit; reviewer verifies the
  remote ref matches the PR head evidence).
- Live-registry smoke (git mode, read-only):
  `python scripts/env_coordination_guard.py status` →
  policy_revision `7d4e6b52…`, mode `BOOTSTRAP_CONTROL` (effective
  `BOOTSTRAP_CONTROL`), claims `ENV-COORD-002-C1` gen 1 `CLAIMED`;
  `scope-check` with `--change modify scripts/env_coordination_guard.py
  --change modify AGENTS.md` → `SAFE_TO_MUTATE = false`,
  reason `FORBIDDEN_PATH`, bound to the exact policy tuple.

Limitations / non-blocking follow-up: no hook or CI integration in this
slice (ENV-COORD-003+); CLI git mode is read-only inspection, not
enforcement; shared-file-exception transitions are validated
(`evaluate_control_transition`) but no writer creates them; admission-gate
close is one-way per generation (recovery creates a new generation via
transfer). Full list in the lane handoff.

### Remediation evidence — R2 (PR #84 CHANGES_REQUIRED) / 2026-09-08

GPT-5.6 Sol review at `6e257905113a4b379ee05e77c7ceda67a9d19ada` required
three P1 repairs; all executed on the same claim/generation/holder with
regression-first tests.

- RED: `python scripts/test_env_coordination_guard.py` →
  `Ran 153 tests … FAILED (failures=15, errors=8)` — 23 failing (all new
  remediation regressions + the 2 tests updated to the corrected
  transfer contract), 130 prior tests passing unchanged.
- GREEN: `Ran 153 tests … OK`; pytest → `153 passed, 12 subtests passed`.
- Reviewer reproducers re-run after repair, all fail closed:
  P1-1 `UNKNOWN(child_alive=False)` → attestation `None`, state
  `QUIESCING`, `TRANSFER_BLOCKED_UNRESOLVED_EFFECTS`;
  P1-2 `complete_transfer` → `safe_to_mutate=False`,
  `TRANSFER_AWAITING_AUTHORIZED_TRANSITION` (no local authority for g+1;
  `activate_transferred_claim(trusted_policy)` is the only authority
  path, bound to real `policy_revision`/`registry_hash`);
  P1-3 exact shared-path overlap with a full §7.3 record validates and
  both participants may mutate it; broader/uncovered overlap still
  `OWNERSHIP_CONFLICT`.
- Other suites re-verified green; `git diff --check` PASS; `status` CLI
  still reads the live registry (`7d4e6b52`, `BOOTSTRAP_CONTROL`).

### Remediation evidence — R3 (continuation review, six blockers) / 2026-09-08

Re-verified from actual state: PR #84 head was still `c0c7de7…` with all
six continuation-review blockers open; same claim/generation/holder
preflight re-run (`origin/main@7d4e6b52…` unchanged).

- RED: `python scripts/test_env_coordination_guard.py` →
  `Ran 181 tests … FAILED (failures=8, errors=18)` — 26 failing (the six
  blockers' regressions + activation tests updated to the §4.4 context
  contract), 155 prior tests passing unchanged.
- GREEN: `Ran 181 tests … OK`; pytest → `181 passed, 15 subtests passed`.
- Repairs: (1) `AdmissionGate` admit/close/reconcile + all reads behind
  one `threading.RLock` — admission-vs-close has a deterministic
  serialization boundary (process-local; adapters own cross-process);
  (2) §7.3 single temporary integration owner enforced for mutation AND
  link crossing (`SHARED_PATH_OWNER_REQUIRED` /
  `SHARED_OWNER_GENERATION_MISMATCH`); (3)
  `activate_transferred_claim(policy, actual_context)` runs the complete
  §4.4 preflight (task/claim/generation/holder/worktree/branch/base/
  policy binding) — policy identity alone raises `MISSING_ACTUAL_CONTEXT`
  or the preflight reason and never opens the gate; (4) live child
  (`child_alive=True`) is undrained in every effect state
  (`TRANSFER_BLOCKED_LIVE_CHILDREN`), `reconcile_effect` preserves the
  child flag unless explicitly reconciled dead; (5) duplicate/conflicting
  shared-file exception records for the same path + participant/
  generation set are rejected (duplicates are NOT idempotent); (6)
  `LOCK_HOLDING_CLAIM_STATUSES` = all §4.1 states except READY/MERGED/
  CLOSED — overlap enforcement applies only to lock-holding claims.
- All six reviewer reproducers re-run post-repair: PASS (straggler admit
  after close fails closed; non-owner shared write denied; wrong-worktree
  activation stays AWAITING with closed gate; live child after reconcile
  blocks until reconciled dead; DUP_SHARED_OWNER →
  INVALID_SHARED_EXCEPTION; CLOSED overlap accepted while active overlap
  still conflicts).
- Deterministic threaded concurrency regressions added (Barrier/Event
  choreography, 200-round admit-vs-close race, 8-admitter sweep).
- Adjacent suites green; `git diff --check` PASS.

### Remediation evidence — R4 (GPT-5.6 Sol R3 review, five P1) / 2026-09-08

Exact-SHA review of the R3 head `7a6eb457230ce07748c0fa82abeb9f9725fdd702`
(CHANGES_REQUIRED) confirmed the six prior blockers fixed and found five
additional contract gaps; all repaired on the same claim/generation/holder
with regression-first tests.

- RED: `python scripts/test_env_coordination_guard.py` →
  `Ran 202 tests … FAILED (failures=12, errors=5)` — 17 failing (the five
  blockers' regressions), 185 prior tests passing unchanged.
- GREEN: `Ran 202 tests … OK` (stable across repeated runs); pytest →
  `202 passed, 15 subtests passed`.
- Repairs:
  1. `_read_current_work()` freezes `origin/main` once and reads the
     document from that exact object (`git show <sha>:…`); the second Git
     read never touches the mutable ref (§3.1 exact policy binding).
  2. New ordered/idempotent `OPERATION_RECONCILED` lifecycle event binds
     operation_id + claim generation, accepts only an explicit terminal
     observation (`SUCCEEDED`/`FAILED`), durably clears
     `has_unresolved_external_operations`, and retains the original
     UNKNOWN execution outcome for audit (`operation_record()`); a later
     `OPERATION_OUTCOME` stays `EVENT_CONFLICT`.
  3. One barrier-level `RLock` serializes `begin_quiesce`,
     `holder_publish`, `coordinator_interrupt`, `complete_transfer`, and
     activation: one g attestation yields at most ONE g+1 handoff; the
     concurrent second transfer fails `TRANSFER_NOT_READY` instead of
     advancing to g3. Process-local, as with the admission gate.
  4. §7.3 global invariant: at most ONE active exception record per
     canonical shared path across ALL participant sets — triangle/pairwise
     coverage of one path is `INVALID_SHARED_EXCEPTION`; three
     participants belong in one record with one owner and one merge order.
  5. `RELEASED_CLAIM_STATUSES = (READY, CLOSED)`: MERGED and
     POSTMERGE_VERIFY hold their scope lock until the authorized CLOSED
     release, and `evaluate_control_transition` now skips released
     records exactly like `validate_registry` (no implicit MERGED
     release). This supersedes the R3 MERGED-releases derivation that was
     flagged for reviewer confirmation.
- All five reviewer reproducers re-run post-repair, all fail closed:
  `M1_PAIR` second git call is `show <frozen-sha>:docs/ai/CURRENT-WORK.md`
  with the text bound to revision N; `M2` unresolved True → False with
  original outcome UNKNOWN retained and `reconciled=SUCCEEDED`;
  concurrent double transfer always exactly one success at generation 2
  with the loser `TRANSFER_NOT_READY` (never generation 3);
  `TRIANGLE_MULTI_OWNER` → `INVALID_SHARED_EXCEPTION`;
  `MERGED_OVERLAP` → `OWNERSHIP_CONFLICT`.
- Concurrency regressions added: decoy-widened attestation-scan double
  transfer race (40 rounds), publish-vs-transfer serialization (25
  rounds), 4-way mixed §4.4 activation race (exactly one activation, no
  partial activation).
- Adjacent suites green (workflow runtimes OK; runtime check PASS 5
  files; split_sql all passed; ci_alert_payload 33 passed);
  `git diff --check` PASS; live `status` CLI smoke reads the real
  registry through the frozen-SHA read (`7d4e6b52`, `BOOTSTRAP_CONTROL`).

### Remediation evidence — R5 (Sol triage of Astra review, five blockers) / 2026-09-08

Sol reviewed R4 head `b3748d265fb83961dd6c00e593a64b64ce0a9448`
(APPROVED_PENDING_INDEPENDENT_FINAL), then triaged the Astra adversarial
review against that exact head: five findings still reproducible; all
repaired on the same claim/generation/holder with regression-first tests.

- RED: `python scripts/test_env_coordination_guard.py` →
  `Ran 219 tests … FAILED (failures=11, errors=1)` — 12 failing (the
  five blockers' regressions), 207 prior tests passing unchanged.
- GREEN: `Ran 219 tests … OK` (stable across repeated runs); pytest →
  `219 passed, 15 subtests passed`.
- Repairs:
  1. Transfer tuple binding: after a SUCCEEDING §4.4 preflight,
     `activate_transferred_claim` additionally requires
     decision.claim_id/generation/holder == the pending barrier tuple
     before any state change or gate open (new reason
     `TRANSFER_TUPLE_MISMATCH`); a valid g1/A decision can never
     activate a pending g2/B runtime.
  2. Publication gate: any `published=False` event is rejected
     (`EVENT_NOT_PUBLISHED`; GOAL_END keeps its pinned
     `GOAL_END_NOT_PUBLISHED`) BEFORE any state mutation, so
     authoritative state/head never move on unpublished evidence and a
     later published retry of the same semantic event applies cleanly
     (tested for all six event types).
  3. Attestation replay re-validation: fresh publication and replay share
     one current-safety-fact gate (`_publication_block_reason`); a replay
     reporting newly discovered `unresolved_external_operations=True`
     demotes TRANSFER_READY → QUIESCING, blocks transfer, and a later
     supported replay re-establishes readiness.
  4. Link/lock parity: `_evaluate_link` skips released (READY/CLOSED)
     claims exactly like registry and control-transition overlap logic;
     RECOVERY_HOLD/STALE_CLAIM/STATE_DRIFT still protect their scope.
  5. Strict goal predecessor: after the first goal, every new GOAL_START
     must directly reference the previous durable terminal GOAL_END event
     (`_last_goal_end_id`); a post-terminal OPERATION event as
     predecessor is rejected with `OUT_OF_ORDER_EVENT`.
- All five reproducers re-run post-repair, all fail closed:
  `A1_WRONG_TUPLE_SAFE=False TRANSFER_TUPLE_MISMATCH AWAITING_AUTHORIZATION
  CLOSED`; `A3_UNPUBLISHED_OUTCOME=EVENT_NOT_PUBLISHED` with head
  unchanged and unresolved retained; `A4_REPLAY` publish
  success/replay-blocked with `QUIESCING` +
  `TRANSFER_BLOCKED_UNRESOLVED_EFFECTS` and transfer blocked;
  `A8_CLOSED_LINK=True None` while RECOVERY_HOLD still
  `LINK_CROSSES_LANE`; `A10_NEW_GOAL_AFTER_NONTERMINAL_HEAD=
  OUT_OF_ORDER_EVENT` with the normal GOAL_END predecessor accepted.
- Adjacent suites green (workflow runtimes OK; runtime check PASS 5
  files; split_sql all passed; ci_alert_payload 33 passed); both scripts
  compile clean; `git diff --check` PASS.

### Remediation evidence — R6 (Sol R5 exact-SHA review, lifecycle compatibility) / 2026-09-08

Sol reviewed R5 head `8f1d9ca49c054959a93643c55e4ba88576ffcb95`
(CHANGES_REQUIRED, Standards/Spec audit): the guard's status vocabulary
was incompatible with the repo's canonical task lifecycle. All repaired
on the same claim/generation/holder with regression-first tests.

- Authority read before designing (no invented semantics): architecture
  §4.1 ("existing repository compatibility states remain valid until
  migrated"), protocol §18 (preferred lifecycle + READY_FOR_IMPLEMENTATION
  / RE-REVIEW_REQUESTED compatibility labels, read in full), ENV-
  ENGINEERING-LOOP §25 progression, and the authoritative CURRENT-WORK
  allowed-statuses list at `origin/main@7d4e6b52` (which additionally
  carries IDLE and DESIGNING); DESIGNING usage pinned from
  `docs/ai/digital-twin/07-ROADMAP.md` and RE-REVIEW_REQUESTED usage
  from `docs/ai/HANDOFF.md` (implementation owner must not act).
- RED: `python scripts/test_env_coordination_guard.py` →
  `Ran 230 tests … FAILED (failures=6, errors=8)` — 14 failing items
  across 11 new R6 regression methods (the 219 prior tests passing
  unchanged, preserving every current-five + historical regression).
- GREEN: `Ran 230 tests … OK` (stable across repeated runs); pytest →
  `230 passed, 25 subtests passed`.
- Repair (vocabulary + deterministic semantics, derivations recorded in
  code comments):
  1. `CLAIM_STATUSES` now accepts the full repo compatibility contract:
     adds `VERIFYING`, `READY_FOR_IMPLEMENTATION`,
     `RE-REVIEW_REQUESTED`, `IDLE`, `DESIGNING`. A registry following
     the still-valid lifecycle stays readable.
  2. `MUTABLE_CLAIM_STATUSES = (CLAIMED, ACTIVE, IMPLEMENTING,
     VERIFYING)`: §18 splits §4.1's ACTIVE working phase into
     IMPLEMENTING → VERIFYING before the REVIEW_REQUESTED gate —
     canonical IMPLEMENTING no longer self-fences implementation, and
     VERIFYING (holder-side verification writing evidence) is equally
     mutable. Transferred generations in IMPLEMENTING activate through
     the ordinary §4.4 preflight (regression included).
  3. Lock/release: `READY_FOR_IMPLEMENTATION` is released like READY
     (engineering-loop §25 pre-implementation slot);
     `RE-REVIEW_REQUESTED` fences exactly like REVIEW_REQUESTED (not
     mutable, lock held); `IDLE`/`DESIGNING` are accepted vocabulary
     with conservative fail-closed semantics — no mutation grant is
     derivable from current repo authority, and §4.5 keeps their scope
     held (inactivity must not silently free scope).
- Reviewer reproducers re-run post-repair: `VERIFYING`,
  `RE-REVIEW_REQUESTED`, `READY_FOR_IMPLEMENTATION` all parse OK;
  `IMPLEMENTING` preflight `SAFE_TO_MUTATE = true`; `VERIFYING`
  preflight true; `READY_FOR_IMPLEMENTATION`/`RE-REVIEW_REQUESTED`
  preflight false `CLAIM_STATUS_NOT_MUTABLE`. Full allowed-status
  vocabulary parses in one registry (18 statuses).
- Recorded for reviewer confirmation (not blockers; conservative
  fail-closed defaults): IDLE/DESIGNING mutation semantics (none
  granted), READY_FOR_IMPLEMENTATION released-like-READY derivation.
  No DECISION_REQUIRED ambiguity was material enough to block the
  repair: every named state had derivable semantics and the two extra
  vocabulary states received fail-closed treatment.
- Adjacent suites green (workflow runtimes OK; runtime check PASS 5
  files; split_sql all passed; ci_alert_payload 33 passed); both scripts
  compile clean; `git diff --check` PASS; live `status` CLI smoke still
  reads the real registry (`7d4e6b52`, `BOOTSTRAP_CONTROL`,
  `ENV-COORD-002-C1` CLAIMED).

### Remediation evidence — R7 (Sol R6 exact-SHA review, READY_FOR_IMPLEMENTATION release defect) / 2026-09-08

Sol reviewed R6 head `038f51e2fd6d1175295450a25e3bb9553bfb0f63`
(CHANGES_REQUIRED, comment 5583791336): R6's "READY_FOR_IMPLEMENTATION
released like READY" derivation was not supported by repo compatibility
usage and permitted overlapping ownership. Repaired on the same
claim/generation/holder with regression-first tests.

- Authority re-verified by the implementation owner (not taken from the
  comment alone): `docs/work-orders/WO-STAB-006-PROPOSAL.md` and
  `WO-STAB-009-PROPOSAL.md` record "Status: ACTIVE —
  READY_FOR_IMPLEMENTATION" with assigned GLM owners and owned files;
  `docs/work-orders/WO-UX-AN-P001-GLM.md` records
  `Status: READY_FOR_IMPLEMENTATION`, `Owner: GLM 5.3`, owned files, and
  allows parallel work only because owned files do not overlap — i.e.
  the state allocates/owns its scope; release semantics were wrong.
- RED: `python scripts/test_env_coordination_guard.py` →
  `Ran 232 tests … FAILED (failures=3)` — exactly the three R7
  regressions (registry overlap, control-transition admission, link
  parity); 229 prior tests passing unchanged (all R1–R6 regressions +
  the ordinary-READY released controls).
- GREEN: `Ran 232 tests … OK` (stable across repeated runs); pytest →
  `232 passed, 25 subtests passed`.
- Repair (smallest): `RELEASED_CLAIM_STATUSES = (READY, CLOSED)`;
  `READY_FOR_IMPLEMENTATION` stays parse-valid and non-mutable but now
  LOCK-HOLDING — registry overlap, control-transition admission, and
  link/scope protection all derive from `LOCK_HOLDING_CLAIM_STATUSES`
  and enforce consistently. R6 code comment corrected with the WO
  evidence; no DECISION_REQUIRED ambiguity (the cited usage is
  unambiguous).
- Reviewer reproducers re-run post-repair:
  `READY_FOR_IMPLEMENTATION_OVERLAP=REJECTED reason=OWNERSHIP_CONFLICT`;
  `READY_OVERLAP=ACCEPTED`; `RE-REVIEW_REQUESTED_OVERLAP` and
  `IMPLEMENTING_OVERLAP` still REJECTED;
  `READY_FOR_IMPLEMENTATION_NEW_OVERLAP valid=False
  reason=OWNERSHIP_CONFLICT`; `READY_NEW_OVERLAP valid=True reason=None`;
  `RE-REVIEW_REQUESTED_NEW_OVERLAP` / `IMPLEMENTING_NEW_OVERLAP` still
  rejected.
- READY released-controls preserved in-suite: `test_ready_does_not_hold_lock`,
  `test_transition_overlap_with_ready_claim_accepted`,
  `test_ready_claim_does_not_block_link_crossing`.
- Adjacent suites green (workflow runtimes OK; runtime check PASS 5
  files; split_sql all passed; ci_alert_payload 33 passed); both scripts
  compile clean; `git diff --check` PASS; live `status` CLI smoke still
  reads the real registry (`7d4e6b52`, `BOOTSTRAP_CONTROL`,
  `ENV-COORD-002-C1` CLAIMED).

### Remediation evidence — R8 (Sol triage of Astra final review, four blockers) / 2026-09-08

Astra final review of R7 head `f217e42ae6d22e10f7dded84ee49211f8013ffb1`
found four blocking defects; Sol independently reproduced all four
(comment 5583791336 → triage comment 5584602143). All repaired on the
same claim/generation/holder with regression-first tests.

- RED: `python scripts/test_env_coordination_guard.py` →
  `Ran 241 tests … FAILED (failures=14)` — all four blockers'
  regressions failing (boundary probe admitted IN_FLIGHT; both path
  aliases evaluated safe; fresh + conflicting uncertainty left
  TRANSFER_READY standing; post-terminal outcome and reconciliation
  applied and stranded the head); 227 prior tests passing unchanged.
- GREEN: `Ran 241 tests … OK` (stable across repeated runs); pytest →
  `241 passed, 33 subtests passed`.
- Repairs:
  1. `complete_transfer` constructs the g+1 `HolderRuntime` privately,
     closes its gate while still private, and only then assigns
     `self.runtime` — the new runtime is never externally observable
     OPEN; the orchestrated boundary probe (intercepting the exact
     publication/close point) now observes `ADMISSION_GATE_CLOSED`, the
     published AWAITING runtime is already CLOSED, failed activation
     keeps it CLOSED, and exact-tuple activation opens it normally.
  2. `canonicalize_path` rejects segments with a trailing `.` or
     trailing ASCII space with `INVALID_PATH` (never trims) — Win32
     aliases of a forbidden file can no longer bypass exact scope
     evaluation; interior dots/non-trailing spaces stay valid; case/
     separator/NFC/traversal tests unchanged.
  3. `holder_publish` invalidates an established `TRANSFER_READY` on
     contrary current safety evidence from the CURRENT holder BEFORE
     identity/replay/conflict handling (fresh attestation id returns
     blocked with state demoted; conflicting payload still raises
     `EVENT_CONFLICT` but only after demotion); `complete_transfer`
     then fails `TRANSFER_NOT_READY`; restoration only via a supported
     replay; non-holder reports still change nothing.
  4. `OPERATION_OUTCOME` and `OPERATION_RECONCILED` require an ACTIVE
     goal — post-terminal operation events are rejected
     `OUT_OF_ORDER_EVENT` before advancing the durable head, so the
     terminal GOAL_END stays the head; the documented legal recovery
     chain (Goal1 START → INTENT → UNKNOWN → Goal1 END(PARTIAL) →
     Goal2 START from the terminal GOAL_END → RECONCILED under the
     active recovery goal → Goal2 END(COMPLETED_VERIFIED) → Goal3
     START legally continues) passes with the original UNKNOWN audit
     retained.
- All four Astra/Sol reproducers re-run post-repair: R8-1 boundary
  `REJECTED/ADMISSION_GATE_CLOSED`, post-state AWAITING_AUTHORIZATION
  with gate CLOSED; R8-2 exact path FORBIDDEN_PATH while both aliases
  REJECTED INVALID_PATH; R8-3 cases A/B demote to QUIESCING with
  `complete_transfer` blocked at generation 1; R8-4 post-terminal
  reconciliation rejected with head staying on the GOAL_END and the
  full recovery chain closing cleanly.
- R5 semantic correction authorized by the Astra finding: the two
  R5 stranded-head tests pinned rejection of a GOAL_START after a
  post-terminal operation event; with post-terminal operation events
  now rejected earlier, those tests were updated to the corrected
  contract (the terminal GOAL_END stays head; the next goal starts
  from it). All other R1–R7 regressions pass unchanged.
- Prior high-risk suites re-run focused (path canonicalization, goal
  lifecycle, reconciliation, unpublished events, transfer barrier,
  admission gate, concurrency, shared-file ownership/uniqueness, lock
  statuses, compatibility statuses, symlink policy): 158 tests OK.
- Adjacent suites green (workflow runtimes OK; runtime check PASS 5
  files; split_sql all passed; ci_alert_payload 33 passed); both scripts
  compile clean; `git diff --check` PASS; live `status` CLI smoke still
  reads the real registry (`7d4e6b52`, `BOOTSTRAP_CONTROL`,
  `ENV-COORD-002-C1` CLAIMED).

### Remediation evidence — R9 (Sol R8 exact-SHA review, goal identity) / 2026-09-08

Sol reviewed R8 head `0fa7de691ddb9b4c0f79ae1c49bb455e9d15b463`: the
four Astra R7 blockers independently verified CLOSED; one new blocking
P2 — active-goal-scoped lifecycle events did not verify
`event.goal_id == active goal`. Repaired on the same
claim/generation/holder with regression-first tests.

- RED: `python scripts/test_env_coordination_guard.py` →
  `Ran 247 tests … FAILED (failures=4)` — the four mismatch regressions
  (CHECKPOINT / OPERATION_INTENT / OPERATION_OUTCOME /
  OPERATION_RECONCILED with a wrong goal_id all applied); 243 prior
  tests passing unchanged.
- GREEN: `Ran 247 tests … OK` (stable across repeated runs); pytest →
  `247 passed, 33 subtests passed`.
- Repair: `LifecycleLog.apply` requires, for every active-goal-scoped
  event (CHECKPOINT, OPERATION_INTENT, OPERATION_OUTCOME,
  OPERATION_RECONCILED), that `event.goal_id` equals the CURRENT active
  goal, failing closed `OUT_OF_ORDER_EVENT` BEFORE any mutation
  (operation registration/outcome/reconciliation records, head, events,
  active-goal state all untouched on rejection). GOAL_END already
  enforced identity; no new reason code needed.
- R8 recovery model preserved and pinned: an old UNKNOWN operation
  (intent under g1) is reconciled by an event identifying the CURRENT
  recovery goal g2 — the reconciliation event's goal_id is NOT required
  to equal the original intent's goal; the full chain Goal1 PARTIAL →
  Goal2 recovery START → RECONCILED(g2) → Goal2 END → Goal3 START
  still applies with the UNKNOWN audit retained.
- Reviewer reproducer re-run post-repair: `INTENT(g999)` and
  `OUTCOME(g999)` under active g1 → `OUT_OF_ORDER_EVENT` with head/events
  unchanged; `RECONCILED(g999)` under recovery g2 → `OUT_OF_ORDER_EVENT`
  with head e3 and unresolved state unchanged; the matching-identity
  recovery chain closes cleanly (unresolved cleared, UNKNOWN audit
  retained, head advanced legally).
- Focused high-risk classes re-run including the new R9 class: 164 OK
  (goal identity, lifecycle, reconciliation, unpublished events,
  transfer barrier, admission gate, concurrency, shared-file
  ownership/uniqueness, path canonicalization, symlink, lock statuses,
  compatibility statuses).
- Adjacent suites green (workflow runtimes OK; runtime check PASS 5
  files; split_sql all passed; ci_alert_payload 33 passed); both scripts
  compile clean; `git diff --check` PASS; live `status` CLI smoke still
  reads the real registry (`7d4e6b52`, `BOOTSTRAP_CONTROL`,
  `ENV-COORD-002-C1` CLAIMED).

### R10 — Overnight exhaustive hardening campaign / 2026-09-09

Campaign: ENV-COORD-002 R10 Overnight Exhaustive Hardening.
Start exact SHA: `7ea9e11508a8a7606d681bdde414770515774c54` (verified =
local HEAD = origin/feat/env-coord-002 = PR #84 head before work).
Base: `origin/main@7d4e6b52c616ff15f86e399a085ef16477d38ef8` (ancestor
verified). Claim `ENV-COORD-002-C1` gen 1 holder
`zcode-env-coord-002-g1-primary`; live registry re-read through the
guard CLI (`7d4e6b52` / registry_hash `2d1b901b…` / BOOTSTRAP_CONTROL /
CLAIMED). `SAFE_TO_MUTATE = YES`; no other writer; `.serena/` untouched.

**Phases completed:** state re-pin; authoritative-source re-read (AGENTS,
Operating Map, origin/main CURRENT-WORK registry + allowed-status list,
this WO, full architecture §1–15, engineering loop §24–27, protocol
§18–23, DEFECT-MEMORY index, A-Wiki pointer — no coordination-specific
A-Wiki content; repo authority governs); R9 baseline reproduced (4
mismatch negatives fail closed with byte-identical state snapshots,
positive controls + R8 recovery chain green); invariant matrix built
internally; adversarial probes across registry parsing, trust/TOCTOU,
status matrix, paths, scope grammar, mutation endpoints, symlinks,
shared-owner exceptions, lifecycle/operations/publication, admission
gate, transfer barrier, attestation identity, concurrency stress,
exception atomicity, reason codes, enforcement truth, CLI, type
boundaries, encapsulation, determinism, cross-subsystem consistency,
historical-defect coverage, test quality.

**New defects found and repaired (all RED → minimal repair → GREEN):**

1. **Registry `version` bool masquerade (P3).** `"version": true`
   accepted: Python `True == 1` defeats `version != REGISTRY_VERSION`.
   Violated schema-integer intent; inconsistent with the existing
   `claim_generation` bool rejection. Repair: strict non-bool int check
   → `UNSUPPORTED_REGISTRY_VERSION`. Regression:
   `TestRegistryParsing.test_registry_version_must_be_real_integer`
   (True/False/1.0/"1"/None all rejected).
2. **Lifecycle schema-int masquerades/crashes (P2).** `event_seq="3"`
   crashed `TypeError` in the monotonic comparison (no GuardFailure);
   `event_seq=2.5` accepted; `claim_generation=True` accepted as
   generation 1. Violated §5 monotonic-integer semantics and §7.1
   fail-closed reasons. Repair: type fencing at the top of
   `LifecycleLog.apply` (`STALE_CLAIM_GENERATION` / `OUT_OF_ORDER_EVENT`)
   before any mutation. Regressions: `TestLifecycleTypeBoundaries`
   (crash-not-reason, float/bool rejection, snapshot-unchanged sweep).
3. **Unhashable shared-exception participant id (P2).**
   `participating_claims` entry with a list `claim_id` crashed
   `TypeError: unhashable type` on the registry lookup. Repair: strict
   non-empty-str check → `INVALID_SHARED_EXCEPTION` (the participant
   generation field already rejected bools — pinned as a regression).
4. **CLI malformed lifecycle document traceback (P2).**
   `validate-lifecycle` on invalid JSON / missing fields / bad
   generation exited rc=1 with a raw traceback instead of the §7.1
   reason contract. Repair: CLI boundary maps
   `TypeError/ValueError/KeyError` to `IO_ERROR` + exit 2. Regression:
   `TestCLI.test_validate_lifecycle_malformed_document_fails_closed`
   (4 malformed shapes).
5. **Preflight `claim_generation` bool masquerade (P2,
   authorization path).** `claim_generation=True` in the execution
   context passed preflight as generation 1 via the equality fence —
   found by the new metamorphic property sweep. Violated §4.2 exact-
   generation fencing. Repair: strict non-bool int check in `preflight`
   → `STALE_CLAIM_GENERATION`. Protected by
   `TestMetamorphicProperties.test_wrong_generation_or_holder_never_
   increases_authorization`.
6. **Control-transition generation bool masquerade (P2).**
   `expected_claim_generation=True` satisfied the §4.3 serialization
   fence as generation 1. Repair: exact-int fencing for expected AND
   proposed generations. Regression:
   `TestControlTransition.test_transition_generation_bool_masquerade_
   rejected` (5 malformed combinations).

**Audited clean (no defect; evidence recorded):** missing/duplicate/
malformed/decoy registry blocks; unsupported version; duplicate claim
ids/tasks; empty IDs; unknown status; forbidden-inside-mutable
(evaluation-level precedence); frozen single `origin/main` read (only
one real Git read exists); decision tuple binding across
preflight/activation; full accepted-status matrix consistent across
registry overlap / transition admission / link crossing (all three
derive from `LOCK_HOLDING_CLAIM_STATUSES`; MUTABLE consumed only by the
shared preflight); scope grammar (segment-boundary matching, wildcard
rejections, case aliases); mutation endpoints (rename/copy/mixed-batch
worst-element fail-closed); symlink matrix (lock/release parity);
§7.3 exceptions (9 adversarial shapes incl. triangle/owner/generation/
merge-order/release); lifecycle transition matrix incl. atomicity
snapshots; operation journal sequences; publication/replay idempotency;
admission gate edge sweep; transfer barrier states; attestation
identity matrix (stale attestation cannot drive g2; old-holder and
new-holder replay behavior); concurrency stress across 4 switch
intervals; decision determinism (identical digests over repeats);
encapsulation (observed: `TrustedPolicy.claims` dicts are observational
but technically mutable in memory — documented limitation, no repair;
trust boundary is at policy construction from hash-bound text); reason
codes; enforcement truth (BOOTSTRAP_CONTROL preserved, no ENFORCING
path reachable without server verification); CLI exit codes. Historical
defect coverage re-verified: 25 sampled regressions from R1–R9 all
present (one per material defect).

**Durable additions:** `TestLifecycleTypeBoundaries` (5 tests),
`TestGoalIdentityMismatch` already from R9, `TestMetamorphicProperties`
(9 bounded deterministic property tests: canonicalization idempotence,
NFC stability, case-alias equivalence, forbidden-scope monotonicity,
generation/holder fencing monotonicity, closed-gate admission
monotonicity, uncertainty monotonicity, replay idempotency/conflict,
goal-identity monotonicity), participant/CLI/registry masquerade
regressions.

**Final verification (exact counts):** standalone suite 4 consecutive
runs OK; pytest **266 passed + 81 subtests**; focused high-risk classes
OK; concurrency stress PASS at switch intervals 1e-6/1e-5/1e-4/0.02;
workflow runtimes OK; runtime checker PASS (5 files); split_sql all
passed; ci_alert_payload 33 passed; py_compile clean; `git diff --check`
PASS; changed paths = exactly the two script files + this WO + the lane
handoff; no secrets/raw data touched; `.serena/` untracked/untouched.

**Known limitations (unchanged + new):** policy object interiors are
technically mutable in memory (trust boundary is construction from
hash-bound text; adapters must treat `TrustedPolicy` as read-only);
Win32 alias rejection covers the authoritative smallest defect
(trailing dot/space); process-local atomicity; scope-check
inspection-only; no hooks/CI/server policy (ENV-COORD-003+); no central
§7.3 writer.

**Unresolved P1/P2:** none. **DECISION_REQUIRED items:** none.
**Readiness:** all campaign phases completed green; candidate is ready
for independent GPT-5.6 Sol exact-SHA review.

### Remediation evidence — R11 (Sol R10 exact-SHA review, five blocker groups) / 2026-09-09

Sol reviewed R10 head `11c910bf15fa7a94c446a919d269df4a24f3b253`
(CHANGES_REQUIRED, comment 5593185043). Start state re-pinned identical;
same claim/generation/holder; four-path scope.

- RED: `python scripts/test_env_coordination_guard.py` →
  `Ran 283 tests … FAILED (failures=65)` — all five blocker groups'
  regressions; 243 prior tests passing (R1–R10 preserved).
- GREEN: `Ran 283 tests … OK` (stable ×3); pytest →
  `283 passed, 217 subtests passed`.
- **A — TrustedPolicy recursive immutability (P1):** new `_freeze`
  (dict→MappingProxyType, list→tuple recursively) applied to the
  validated registry snapshot returned by `validate_registry`;
  `_thaw` + MappingProxyType acceptance keep `validate_registry`
  re-entrant; collection checks tuple-tolerant. Post-construction
  mutation of claims/scope lists/status/holder/generation/task/branch/
  worktree/raw_registry/shared-exception owner/participants/merge_order/
  release_condition is now IMPOSSIBLE (TypeError), and authorization is
  byte-identical before/after attempts under a constant registry_hash
  (Sol's frontend reproducer closed: mutation blocked, still
  FORBIDDEN_PATH, hash stable).
- **B — base ancestry exact bool (P1):** preflight authorizes only
  `base_ancestor_of_head is True`; "false"/"0"/1/1.0/"true"/[]/{}/None
  all fail `BASE_NOT_ANCESTOR`. Transferred-claim activation inherits
  the behavior (regression pins wrong-value activation stays
  AWAITING_AUTHORIZATION with gate CLOSED; exact-True activates).
- **C — enforcement verification exact bool (P1):**
  `effective_enforcement_mode` accepts only exact `True` as verified
  server enforcement; ENFORCING/HARDENED with any truthy masquerade
  report `ENFORCEMENT_NOT_ACTIVE` (full 4-mode boundary matrix pinned).
- **D — lifecycle publication exact bool (P1):** `published` must be
  exact `True` to apply; False unpublished; every non-bool masquerade
  ("false"/"true"/1/0/None/"1"/2.0/[]/{}) fails closed before mutation
  across all six event classes (EVENT_NOT_PUBLISHED; GOAL_END keeps
  GOAL_END_NOT_PUBLISHED). The "false"-terminated-goal reproducer is
  closed (active goal unchanged).
- **E — lifecycle schema boundary (P1):** log `claim_generation` exact
  positive non-bool int in the constructor (`STALE_CLAIM_GENERATION`);
  CLI `int(...)` coercion removed (true/1.0/"1"/0/-1/None all rc=2, no
  silent normalization); identity fields `event_id`/`previous_event_id`/
  `goal_id` exact non-empty strings (`OUT_OF_ORDER_EVENT`) — the
  GOAL_START(goal_id=None) → invisible-active-goal → second-start chain
  is impossible; `task_id` exact non-empty string and one log binds one
  task identity (first applied event binds; mismatch → `WRONG_CLAIM`),
  derived from the registry's 1:1 claim↔task mapping — the narrow
  constructor-vs-inference ambiguity required no DECISION_REQUIRED
  because consistent binding alone satisfies the reviewer's minimum.
- Reviewer reproducers re-run post-repair: A mutation blocked + hash
  stable + FORBIDDEN_PATH; B False/True/"false"/"0"/1 exact; C
  ENFORCING evidence False/"false"/"0"/1 → ENFORCEMENT_NOT_ACTIVE,
  True → ENFORCING; D GOAL_END("false") rejected with goal still
  active; E GOAL_START(None) and task_id=123 rejected.
- Adjacent suites green (workflow runtimes OK; checker PASS 5 files;
  split_sql all passed; ci_alert 33 passed); py_compile clean;
  `git diff --check` PASS; live `status` smoke reads the real registry
  (`7d4e6b52`, BOOTSTRAP_CONTROL, CLAIMED).

### FINAL LONG-RUN HARDENING CAMPAIGN (Prompts 1–10) / 2026-09-09

Campaign: ENV-COORD-002 R11+ long-run hardening (10-prompt campaign).
Start SHA (before Prompt 1): `11c910bf15fa7a94c446a919d269df4a24f3b253`.
Checkpoint SHAs: Prompt 1 (R11 five blockers) → `3ac65d6235430b1e8c5
59 84c1791fd197a75c85c`; Prompts 2–9 fixes + Prompt 10 packet → the
final freeze commit (the remote PR #84 head after this push). Base:
`origin/main@7d4e6b52c616ff15f86e399a085ef16477d38ef8`. Claim
`ENV-COORD-002-C1` gen 1 holder `zcode-env-coord-002-g1-primary`.

**Prompt 1 — R11 blockers (all closed, see R11 section above):**
TrustedPolicy deep immutability; base-ancestry exact-bool; enforcement
verification exact-bool; lifecycle publication exact-bool; lifecycle
schema boundary (log generation, identity fields, task binding, CLI
de-coercion).

**Prompt 2 — policy/evidence-binding deep audit (audited clean; pinned):**
all 13 obtainable mutation surfaces blocked; `claims`/`raw_registry`
intentionally alias ONE immutable mapping (aliasing cannot create
authorization/evidence drift under full immutability); deepcopy of
policy interiors is isolated; Decisions frozen and hash-stable;
policy_revision type boundaries (None/""/123/[]/{}) →
INVALID_CLAIM_FIELD; frozen revision/text pair consistent. Durable
regressions: `TestPolicyEvidenceBinding` (5 tests).

**Prompt 3 — lifecycle schema/state-machine (one repair):**
`OPERATION_INTENT` with None/empty/non-str `operation_id` was accepted —
unidentifiable operations could be journaled (§5.5 stable identity).
Repair: exact non-empty-string operation_id (`OUT_OF_ORDER_EVENT`)
before registration. Also pinned: sequence gaps are legal monotonic
progress (dup/lower still rejected); post-terminal
CHECKPOINT/INTENT/OUTCOME/RECONCILED/second-GOAL-END all rejected with
snapshot-verified atomicity. New tests in `TestLifecycleSchemaBoundary`.

**Prompt 4 — boolean/coercion sweep (audited clean; no repair):**
zero remaining `int()` coercion sites; every exact-bool field from
R10/R11 holds; `unresolved_external_operations` and `child_alive`
masquerades are directionally fail-closed — the dangerous direction
("false" string clearing uncertainty or unblocking a child) cannot
occur; truthy masquerades conservatively block. Evidence tables in the
lane handoff.

**Prompt 5 — exception atomicity/stale handles (audited clean):**
representative rejection classes leave authoritative state unchanged
(snapshot-verified in suite); the one authorized fail-side mutation
(current-holder contrary quiescence demoting stale TRANSFER_READY
before EVENT_CONFLICT) is explicitly tested. Stale-handle audit: after
transfer+activation the old `HolderRuntime` remains CLOSED (admission
rejected); a caller may poke the stale object's gate attribute but the
stale runtime is detached from the barrier — no authorization path
consumes it (documented limitation, not a bypass).

**Prompt 6 — paths/scope/symlink/shared-owner (audited clean):**
shared-owner single-writer, non-owner denial, and owner link-crossing
into the exact shared path verified correct under the R11 frozen-policy
structures; no Windows semantics broadened.

**Prompt 7 — concurrency/transfer/quiescence (audited clean):**
deterministic races (double transfer, admit-vs-close ×200, 8-admitter
sweep, publication boundary probe, mixed activation race) all green;
concurrency class stress ×3 plus R10's four switch-interval sweep.

**Prompt 8 — aliasing/encapsulation (one repair, P2):**
`LifecycleEvent` is frozen but its `payload` dict was shared with the
caller — post-apply mutation through that reference rewrote durable
evidence and permanently changed replay/conflict semantics (deterministic
reproducer: stored payload became "MUTATED-AFTER-APPLY"; the ORIGINAL
semantic payload then conflicted). Repair: `LifecycleLog.apply` stores a
`copy.deepcopy` of the event after every validation and before any
mutation — durable records are detached from caller references;
operation-record intents are detached too. Regressions:
`TestDurableEventIsolation` (3 tests). `operation_record()` returns a
fresh dict (verified); attestation storage is not caller-accessible;
`Decision`/`TransitionValidation`/`ScopeExpr`/`ModeDecision` frozen-safe.

**Prompt 9 — defect history + test quality (audited clean):** every
material R1–R11 defect maps to at least one executable regression
(mapping recorded in the lane handoff); classes run individually and in
suite with identical results (no order/isolation dependence); repeated
runs stable.

**Prompt 10 — final freeze:** this packet; final verification battery
recorded in the lane handoff R11+ section; final SHA = the remote PR
#84 head after this push.

## Stop condition

Implementation owner stops at `REVIEW_REQUESTED`; must not self-merge and must
not modify central claim/SSoT files.

## One next safe action

After the bootstrap claim PR is independently reviewed and merged, create the
isolated `feat/env-coord-002` worktree from that exact main, launch one
GLM-5.3 MAX ZCode context with holder ID
`zcode-env-coord-002-g1-primary`, run RED tests first, then implement only this
slice.


## Result ? R12 final campaign remediation / 2026-09-14

- **Trigger:** GPT-5.6 Sol exact-SHA review of PR #84 head
  `e212689f5f27c0a88b7da5060b7c8df3f0970a1e` returned
  `CHANGES_REQUIRED` for five remaining safety-contract groups: durable event
  observation aliasing, `child_alive` exact evidence, quiescence external-
  uncertainty exact evidence, TransferBarrier generation/stable identities,
  and admission/quiescence stable IDs.
- **Actual-state gate:** remote branch/local HEAD matched `e212689...`; worktree
  tracked tree was clean with protected untracked `.serena/` only; actual PR
  scope remained exactly the four claim-owned paths. `origin/main` advanced by
  one non-overlapping design-doc commit (`a92bfec...`), which is integrated
  before the final review candidate is frozen.
- **Execution note:** this bounded R12 repair was executed by GPT-5.6 Sol via
  Remote Desktop Commander under the user's explicit 2026-09-14 instruction
  permitting Sol to complete bounded work. No second parallel implementation
  context was launched and no mutable scope was expanded. The durable claim/
  generation remains `ENV-COORD-002-C1` / g1; this note records actual
  execution rather than pretending the historical GLM model label changed.
- **RED:** nine new regression methods produced **303 tests / 55 failures + 4
  errors** on the prior implementation. Failures reproduced the five review
  groups, including unhashable stable IDs raising raw `TypeError`.
- **Repairs:** authoritative lifecycle event history is private and all public
  observations/`apply()` returns are detached deep copies; admission operation
  IDs are exact non-empty strings; `child_alive` is exact bool (or `None` only
  for reconciliation preserve-state); quiescence
  `unresolved_external_operations` is exact bool; TransferBarrier requires a
  positive exact-int generation plus exact non-empty claim/holder identities;
  `new_holder_id`, attestation ID and latest lifecycle event ID fail closed
  before any state mutation/publication.
- **GREEN:** standalone guard suite **303/303 PASS**; pytest **303 passed + 298
  subtests**; workflow action runtime suite **14/14 PASS**; workflow runtime
  checker PASS (**5 workflow files**); split_sql PASS; CI-alert payload
  **33/33 PASS**; `py_compile` PASS; `git diff --check` PASS.
- **Scope/security:** no hook/workflow/server/frontend/schema/Supabase/data
  mutation; no secrets/raw operational data read or persisted; `.serena/`
  remains untracked and untouched.
- **Status:** `REVIEW_REQUESTED`; `ENV-COORD-003` remains blocked until this
  exact candidate receives fresh review and the required high-risk independent
  final gate.
- **Merged-base freeze:** integrated `origin/main@a92bfec2ffd705bec2a899995026d913412d1f52`
  with no conflict. Full post-integration battery remained green: standalone
  **303/303**, pytest **303 + 298 subtests**, workflow runtime **14/14**, runtime
  checker 5 files PASS, split_sql PASS, CI-alert **33/33**, py_compile and
  diff-check PASS. PR-relative scope remains exactly the four claim-owned paths.
- **ONE next safe action:** push this merged-base candidate, bind all remote/CI
  evidence to the resulting exact PR head, then perform a fresh exact-SHA Sol
  coordinator review; only an unchanged Sol-approved SHA proceeds to the
  independent high-risk final review before merge.

## Result — R13 malformed operation_id fencing / 2026-09-16

- **Trigger:** completion of the R12 stable-identity hardening — the
  OPERATION_OUTCOME / OPERATION_RECONCILED apply paths and the
  `operation_record` audit seam still consulted the operation container before
  validating `operation_id`, so a malformed or unhashable id could raise a raw
  `TypeError` instead of failing closed.
- **Repairs:** `operation_record` fences ids via `_require_stable_id` before
  dict access; the OUTCOME and RECONCILED apply paths require a
  non-empty-string `operation_id` before consulting the operation container.
  Reason semantics: lifecycle apply rejects with `OUT_OF_ORDER_EVENT`; the
  audit seam rejects with `INVALID_CLAIM_FIELD`. A well-formed unknown string
  id still raises `UNKNOWN_OPERATION` (malformed ≠ unknown). Three regression
  tests pin retry atomicity on every seam: rejected events consume no sequence
  and leave no partial state.
- **Baseline evidence (independently rechecked by Sol before commit):**
  standalone guard suite **306/306 PASS**; pytest **306 passed + 313
  subtests**; `py_compile` PASS; `git diff --check` PASS.
- **Scope:** R13 touched only the two scripts; PR scope remains exactly the
  four claim-owned paths. `.kilo/` and `.serena/` remain protected untracked
  state, untouched.
- **Status:** `REVIEW_REQUESTED`; do not merge PR #84 and do not activate
  ENV-COORD-003.
- **Merged-base freeze:** integrated `origin/main@bf26cb523c375f44d3bdd0ee9a6d0d66f1eb81bb`
  cleanly (GISTDA-only movement: `ENV-INT-GISTDA-CORE-001`, five files with no
  overlap with PR scope). Full post-integration battery: standalone **306/306
  PASS**; pytest **306 passed + 313 subtests**; `py_compile` PASS; `git diff
  --check` and `git diff --check origin/main...HEAD` PASS; PR-relative scope
  remains exactly the four claim-owned paths.
- **ONE next safe action:** fresh exact-SHA Sol acceptance review of this
  pushed head plus an independent non-authoring high-risk review; only after
  both pass on an unchanged SHA may merge proceed.

## Result — R14 structural boundary fencing / 2026-09-16

- **Trigger:** independent review of the R13 head `e3af986d…` found three
  raw-exception escapes at public trust boundaries: shared-exception
  `merge_order` malformed elements (raw `TypeError` from `set()`/`sorted()`),
  control-transition `proposed_mutable_scope` malformed container (raw
  `TypeError` from iteration; a `str`/`dict` container silently char/key
  iterated), and preflight `worktree` malformed type (raw `AttributeError`
  in `_normalize_worktree`). The structural-type audit of the same class
  found two more members: an unhashable `proposed_claim_id` crashed the
  virtual-claim dict / pair frozenset, and scalar/empty proposed claim ids
  silently degraded to other reasons instead of an identity rejection.
- **RED:** new `TestR14StructuralBoundaryFencing` (12 methods) recorded
  standalone **318 tests / 6 failures + 20 errors** (26 failing items = the
  20 raw-crash shapes + 6 wrong-typed-outcome shapes, all in the new class;
  306 prior tests passing unchanged, R13 included); pytest **26 failed /
  318 passed + 361 subtests**.
- **Repairs (minimal, existing reason semantics only; no new reason codes,
  no authorization widening; R13 preserved):**
  1. `merge_order` elements must be exact non-empty strings before any
     `set()`/`sorted()` call → `INVALID_SHARED_EXCEPTION`; string entries
     keep exact-permutation semantics (malformed-type ≠ wrong-permutation).
  2. `evaluate_control_transition` requires `proposed_mutable_scope` to be
     a list/tuple → `INVALID_CLAIM_FIELD` (elements keep the R1
     `INVALID_SCOPE_EXPRESSION` grammar fence); `proposed_claim_id` is a
     stable identity (R12/R13 class) — only `None` (absent) or an exact
     non-empty string may reach the dict/frozenset containers →
     `INVALID_CLAIM_FIELD`. Fail-closed-only behavioral note: scalar/empty
     proposed claim ids previously produced `INVALID_SHARED_EXCEPTION` or
     `OWNERSHIP_CONFLICT` on some shapes; they now reject uniformly at the
     identity fence before any container access.
  3. preflight `worktree` must be an exact string; JSON-null / number /
     container values deny with the existing `WORKTREE_MISMATCH` Decision
     (the trusted claim side was already `_require_str`-validated by
     `validate_registry`; missing key keeps its existing mismatch denial).
- **Audited clean (typed outcomes pinned as regressions, no repair):**
  `integration_owner_claim_id` (every JSON-like value already fails the
  participation check with `INVALID_SHARED_EXCEPTION`), the
  `authorized_shared_exceptions` container (list fence + documented
  `None`-absent semantics), the preflight equality fields
  (task/claim/holder/branch/generation/ancestry — typed Decisions with
  their existing reasons for every JSON-like value), and malformed scope
  elements (`INVALID_SCOPE_EXPRESSION`).
- **Bounded adversarial sweep:** 31-probe matrix over the three seams plus
  the audited fields → **0 raw `TypeError`/`AttributeError`**; every
  JSON-like malformed input yields a typed `GuardFailure` or a typed
  `Decision` (`WORKTREE_MISMATCH` denials).
- **GREEN:** standalone **318/318 PASS** (stable across consecutive runs);
  pytest **318 passed + 387 subtests**; focused high-risk classes (shared
  exception, exception uniqueness, control transition, preflight fencing,
  lifecycle type boundaries, operation reconciliation incl. R13, R14) →
  **93 passed + 96 subtests**; workflow runtimes OK; runtime checker PASS
  (5 workflow files); split_sql PASS; CI-alert **33/33 PASS**; `py_compile`
  PASS; `git diff --check` PASS.
- **Base freeze:** `origin/main` re-fetched before freeze and unchanged at
  `bf26cb523c375f44d3bdd0ee9a6d0d66f1eb81bb` (already integrated by R13's
  merge `ba3d305`; verified as an ancestor of HEAD). Live `status` smoke
  reads the real registry through the frozen-SHA read (`bf26cb5`,
  `BOOTSTRAP_CONTROL`, `ENV-COORD-002-C1` gen 1 `CLAIMED`).
- **Scope:** code changes are confined to the two scripts; this WO + the
  lane handoff carry evidence only. PR-relative scope vs `origin/main`
  remains exactly the four claim-owned paths. `.kilo/` and `.serena/`
  remain protected untracked state, untouched.
- **Status:** `REVIEW_REQUESTED`; do not merge PR #84; do not activate
  ENV-COORD-003.
- **ONE next safe action:** fresh exact-SHA Sol acceptance review of the
  pushed R14 head, then the independent non-authoring high-risk final
  review; only after both pass on an unchanged SHA may merge proceed.

## Result — R15 mandatory transition-invariant closure / 2026-09-17

- **Trigger + verdict supersession:** the independent review verdict of
  `APPROVED` on the R14 head `7fa38cc2…` is **superseded/invalidated**:
  it missed Sol's deterministic `task_id` blocker (P1-1 below). R15 closes
  that blocker's whole contract class — `evaluate_control_transition`
  must never return `valid=True` for a transition contradicting mandatory
  identity/scope/global-shared-path invariants of architecture
  §§4.2, 4.3, 7.3 and `validate_registry`.
- **Start state (re-verified before mutation):** HEAD
  `7fa38cc2c9bc539600e13f7407575e5b6924838d` = `origin/feat/env-coord-002`
  = PR #84 head; `origin/main@bf26cb523c375f44d3bdd0ee9a6d0d66f1eb81bb`
  (ancestor-verified, integrated by R13's merge); tracked tree clean;
  `.kilo/` + `.serena/` protected untracked. Live registry via guard CLI:
  policy_revision `bf26cb5…`, registry_hash `2d1b901b…`,
  `BOOTSTRAP_CONTROL`, claim `ENV-COORD-002-C1` gen 1 `CLAIMED` with
  matching holder/worktree/branch — C1/g1 authority intact.
- **RED (against unchanged code, recorded truthfully):** new
  `TestR15MandatoryTransitionInvariants` (13 methods) → standalone
  **331 tests / 24 failures + 8 errors** (32 failing items = 12 malformed/
  absent `task_id` shapes, 4 empty-scope shapes, 3 claim-id duplication,
  2 reassignment rename, 3 shared-path re-coverage, 2 empty-exceptions
  errors, 6 raw-`AttributeError` proposal-container shapes; the 318 prior
  tests + the 7 new positive controls passing); pytest **32 failed /
  330 passed + 387 subtests**.
- **Repairs (minimal; existing reason semantics; no authority widening):**
  1. **P1-1** `task_id` requires an exact non-empty string BEFORE the
     claim lookup (`GuardFailure(INVALID_CLAIM_FIELD)`, mirroring
     `validate_registry`'s `_require_str` contract) — malformed, absent or
     empty values can no longer validate as a "new disjoint task".
  2. **P1-2** `proposed_mutable_scope` `[]`/`()` (and omitted, which
     reads as empty) rejected with `GuardFailure(INVALID_CLAIM_FIELD,
     "…must be a non-empty list")` for new claims AND reassignments —
     registry-grade non-empty scope; non-empty tuple/list carriers stay
     valid.
  3. **P1-3** claim_id immutability (§4.2): new task + supplied
     `proposed_claim_id` duplicating ANY existing claim id — including
     released/CLOSED records — returns `DUPLICATE_CLAIM` (registry's own
     duplicate-id reason); existing-task reassignment with a different id
     (fresh or borrowed) returns `WRONG_CLAIM` (preflight's task↔claim
     binding reason); `None` (not separately supplied) and exact-equal id
     remain valid; a fresh unique id on a genuinely new task remains
     valid. Both checks run before shared-exception processing, so a
     duplicate id can never masquerade as a virtual participant and
     overwrite a real claim record.
  4. **P1-4** §7.3 global single shared-file record: canonical paths
     covered by authoritative `policy.shared_exceptions` seed the
     uniqueness set (`pre_claimed_paths`) of the proposal-exception
     validator, so re-covering an authoritative path fails closed
     `INVALID_SHARED_EXCEPTION` (same reason/message class as the
     registry's one-record-per-path invariant). No replace semantics
     invented — a future explicit replacement contract would have to
     reopen this deliberately.
  5. **P2 pin (deliberate):** empty `authorized_shared_exceptions`
     container (`[]`/`()`) is equivalent to absent — it must NOT require
     `proposed_claim_id` and does not reject the proposal; non-empty
     exceptions still require `proposed_claim_id`.
- **§4.3 same-class audit (per instruction):** `expected_policy_revision`
  and `expected_registry_hash` — equality-fenced against trusted strings,
  every malformed value yields typed `STALE_POLICY_REVISION`/
  `STALE_REGISTRY_HASH` (fail-closed; no repair).
  `expected/proposed_claim_generation` — R10 exact-int fences hold (no
  repair). Scope elements — R1 `INVALID_SCOPE_EXPRESSION` (no repair).
  Exception-record interiors — fenced by
  `_validate_and_index_shared_exceptions` R3/R10/R14 (no repair).
  **One same-class raw-exception member repaired:** a non-mapping
  `proposal` container crashed with raw `AttributeError` on `.get` — now
  `GuardFailure(INVALID_CLAIM_FIELD)` at the seam top. **Audited clean,
  documented caller-contract oddity (not repaired):** a bool
  `proposed_claim_generation=True` feeding the virtual-claim generation
  cannot produce `valid=True` because the final exact-int generation
  fence rejects it after exception indexing (fail-closed ordering).
- **Bounded matrix (focused R15 run):** **13 passed + 31 subtests** —
  every P1 closed (12 task_id shapes; []/() × new/reassignment; duplicate
  active + CLOSED ids; fresh + borrowed rename; 3 canonical/case-alias/
  separator-alias shared-path re-coverages; 6 container shapes) and every
  positive control preserved (well-formed new/reassignment, non-empty
  tuple scope, fresh unique id, same-id reassignment, exception on an
  uncovered path, empty-exceptions ≡ absent).
- **GREEN battery:** standalone **331/331 PASS** (stable across
  consecutive runs); pytest **331 passed + 418 subtests**; focused
  transition/R13/R14/R15 selection **36 passed + 110 subtests**; workflow
  runtimes **14/14 PASS**; runtime checker PASS (**5 workflow files**);
  `test_split_sql.py` all passed; CI-alert **33/33 PASS**; `py_compile`
  both scripts PASS; `git diff --check` PASS; live `status` CLI smoke
  reads the real registry (`bf26cb5`, `BOOTSTRAP_CONTROL`,
  `ENV-COORD-002-C1` gen 1 `CLAIMED`).
- **Base freeze:** `origin/main` re-fetched before freeze and unchanged
  at `bf26cb523c375f44d3bdd0ee9a6d0d66f1eb81bb`; already an ancestor of
  HEAD (R13 merge `ba3d305`) — nothing to integrate, no conflict.
- **Scope:** code changes confined to the two scripts; this WO + the lane
  handoff carry evidence only. PR-relative scope vs `origin/main` remains
  exactly the four claim-owned paths. `.kilo/` and `.serena/` remain
  protected untracked state, untouched.
- **Status:** `REVIEW_REQUESTED`; do not merge PR #84; ENV-COORD-003
  stays blocked pending fresh review.
- **ONE next safe action:** fresh Sol exact-SHA review of the pushed R15
  head by a reviewer bound to this exact SHA, then an independent
  non-authoring high-risk final review; only after both pass on an
  unchanged SHA may merge proceed.

## Result — R16 duplicate-JSON authority fencing / 2026-09-18

- **Trigger:** fresh GPT-5.6 Sol exact-SHA review of PR #84 head `fcb85e393705e0325a53ef53ba7aaa4ec898c05c` found a P1 fail-closed defect: ordinary `json.loads()` collapsed duplicate JSON object member names before registry semantic validation. Durable review finding: PR #84 comment `issuecomment-5731513884`.
- **Deterministic reproducer:** one claim object containing both `"status": "CLOSED"` and `"status": "CLAIMED"` was accepted by `load_trusted_policy`; the parsed authority became `CLAIMED`.
- **Execution:** bounded repair authored by GPT-5.6 Sol through Remote Desktop Commander under the user's explicit 2026-09-18 instruction to use RDC as fallback while Worker 1–5 are unavailable. Claim scope/generation are unchanged; no overlapping writer was launched.
- **RED:** new `TestR16DuplicateJsonMembers` produced 5 failing subcases across wrapper-level `coordination_registry`, registry `enforcement_mode`, and claim `status` / `claim_generation` / `execution_holder_id` duplicate members.
- **Repair:** one duplicate-detecting JSON object-pairs hook now rejects repeated member names at every object level with typed `REGISTRY_MALFORMED_JSON`; both trusted-registry parse sites use the same helper, so ambiguity is rejected before information is lost. Exact raw-block hash semantics are preserved.
- **GREEN:** standalone **334/334 PASS**; pytest **334 passed + 421 subtests**; adjacent workflow/split-SQL/CI-alert **47/47 PASS**; workflow runtime checker **5 files PASS**; `py_compile` PASS; `git diff --check` PASS; direct duplicate-status reproducer now fails closed with `REGISTRY_MALFORMED_JSON`.
- **Scope:** production/test changes only in the two scripts; this Work Order + lane handoff carry evidence. No `CURRENT-WORK.md`, architecture, workflow, frontend, Supabase, schema, data, secret, or raw operational-data mutation.
- **Status:** `RE-REVIEW_REQUESTED`; do not merge PR #84 and do not activate ENV-COORD-003.
- **ONE next safe action:** freeze/push the R16 exact SHA, bind CI and focused Sol rereview to that SHA, then obtain the required independent non-authoring high-risk final review before merge.

## Result — R17 claim dependencies schema + nonfinite JSON fencing / 2026-09-20

- **Trigger:** deterministic review of the R16 head `a7577c22948e4c345d7a91221caf8d02137c029b` found two fail-closed blockers: (1) required claim field `dependencies` had no schema validation — `None`, `7`, `True`, `1.5`, plain strings, objects, and NaN were all accepted although this WO requires validation of required schema/claim fields; (2) the shared trusted JSON parser accepted the non-standard constants `NaN`/`Infinity`/`-Infinity` because Python `json.loads` is permissive, conflicting with the canonical-JSON malformed-registry fail-closed contract.
- **Deterministic reproducers (exact parent, pre-repair):** all 14 malformed `dependencies` shapes (null/int/bool/float/string/object carriers, plus null/number/bool/float/empty-string/nested-container elements including NaN) were ACCEPTED by `load_trusted_policy`; textual `NaN`/`Infinity`/`-Infinity` parsed through to float values inside the frozen policy (e.g. `dependencies = (nan,)`).
- **RED:** new `TestR17ClaimDependenciesSchema` + `TestR17NonfiniteJsonConstants` (10 methods) → focused pytest **30 failed / 8 passed** (28 failing subtests + 2 failing methods across the two blocker matrices and the CLI boundary; the 8 passing = positive controls and pins: empty list, well-formed list, tuple re-entry, duplicate+nonfinite interplay, exact raw-block hash); standalone focused `Ran 10 tests … failures=30`. The 334 prior tests were untouched.
- **Repairs (minimal; existing reason semantics only; no new reason codes):**
  1. `validate_registry` fences `dependencies` as a JSON array/list (internal tuple carrier compatible, mirroring the `_parse_scope_list` fence) of zero or more exact non-empty strings; empty list means no dependencies; scalar/object/null carriers and malformed/non-string/empty elements reject `INVALID_CLAIM_FIELD`. No dependency-resolution semantics were implemented.
  2. `_parse_registry_json` — the one shared parse helper used by BOTH trusted parse sites (`extract_registry_block` candidate scanning and `load_trusted_policy`) — now passes `parse_constant`, rejecting `NaN`/`Infinity`/`-Infinity` ANYWHERE in the document at the parse boundary with `REGISTRY_MALFORMED_JSON`, before semantic validation. R16 duplicate-member detection and exact raw-block `registry_hash` semantics are preserved (both pinned by tests).
- **GREEN:** standalone **344/344 PASS**; pytest **344 passed + 450 subtests passed**; focused parser/schema/adversarial selection (RegistryParsing + R16 + R17 + TypeBoundaries + PolicyEvidenceBinding + CLI) **61 passed + 64 subtests**; workflow runtimes **14/14 PASS**; runtime checker PASS (**5 workflow files**); `test_split_sql.py` all passed; CI-alert **33/33 PASS**; `py_compile` PASS; `git diff --check` PASS; live `status` smoke reads the real registry (`bf26cb5`, registry_hash `2d1b901b…`, `BOOTSTRAP_CONTROL`, `ENV-COORD-002-C1` g1 `CLAIMED`).
- **Bounded adversarial sweep (beyond the suite):** 3 duplicate-member shapes (wrapper/claim/dependencies-member) + 16 nonfinite positions (3 constants × dependencies element / status / policy revision / nested claims container) + combined duplicate+NaN + 2 number-overflow probes + 13 programmatic carriers (incl. `set`/`frozenset`/`bytes`) + 9 element shapes (incl. programmatic nan/inf) → **0 raw exceptions, 0 acceptance leaks**; every rejection is a typed `GuardFailure`. Recorded residual: a float-overflow NUMBER literal (`1e999` — value-inf but not the constant token) parses to `inf` and is rejected by the downstream field fences (`INVALID_CLAIM_FIELD`) rather than at the parse boundary — fail-closed either way; no field accepts arbitrary floats.
- **Base freeze:** `origin/main` re-fetched before freeze, unchanged at `bf26cb523c375f44d3bdd0ee9a6d0d66f1eb81bb` (ancestor of HEAD verified) — nothing to integrate, no conflict.
- **Scope:** code changes confined to the two scripts; this WO + the lane handoff carry evidence only. `.kilo/` and `.serena/` remain protected untracked state, untouched. No hooks/CI/server/frontend/Supabase/data mutation; no secrets or raw operational data read/persisted.
- **Status:** `RE-REVIEW_REQUESTED`; do not merge PR #84; ENV-COORD-003 stays blocked.
- **ONE next safe action:** bind fresh Sol rereview plus the independent non-authoring high-risk final review to the pushed R17 exact SHA; only after both pass on an unchanged SHA may merge proceed.
