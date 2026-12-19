---
name: deep-simplify
description: >-
  Audit existing code and architecture for over-engineering and safely subtract
  accidental complexity while preserving external contracts and proving
  behavioral equivalence. Run only when explicitly requested to simplify or
  audit complexity.
disable-model-invocation: true
license: MIT
---

# Deep Simplify

Subtract accidental complexity across code, runtime mechanisms, config, deps, scripts, and tests without changing external behavior.

## Operating Posture

- **Defeat cosmetic timidity:** Complexity bears the burden of proof. Sweep top-down (`L1 → L6`) from runtime mechanisms and layers down to control flow. *"It's already there"*, *"clean architecture"*, *"tests mock it"*, and *"might need a second impl"* are not defenses. Out of scope: renames, formatting, or code-golf (`if/else` → nested ternary) removing zero concepts, states, branches, layers, or deps.
- **Defeat destructive simplification:** Fewer lines are not simpler. Never guess-delete unexplained fences, merge independent policies into flag-driven helpers, or weaken external contracts. **"Already simple and load-bearing — no changes needed"** is a first-class outcome.

## Operating Modes

**Action** (`Diagnostic Audit` read-only vs. `Surgical` edit + verify) × **Scope** (`Diff / PR` changed files + immediate seams vs. `Module / Subsystem` traced from entrypoints inward).

1. **Explicit verb wins:** read-only alone (`audit`, `inspect`, `plan`) → **Audit**; edit (`simplify`, `prune`, `collapse`, or mixed *"audit and simplify"*) on a bounded target → **Surgical**, on a whole repo or unbounded target → **Audit first** (ranked plan + confirm slice).
2. **Bare invocation:** narrow diff/PR or ≤3 focused files with runnable tests → **Surgical**; broad module/subsystem or unrunnable tests → **Audit first** and confirm before editing (clean tree with no target → ask scope or Audit).
3. **Safety downgrade (in Surgical):** report findings with `Uncertain` consumers, uncharacterizable weak coverage, or Hard Rule #4 blast radius as Proposals instead of editing unilaterally.

## Hard Rules

1. **Only subtract or simplify.** No new features, unrelated refactors, speculative abstractions, or style-only churn.
2. **Chesterton's Fence and Hazards #1–#6 first** (Gate Step 1).
3. **Preserve external contracts and prove equivalence** — never weaken tests or drop uncovered branches (Protocol Step 4).
4. **Confirm irreversible or contract-changing mutations:** propose — never unilaterally execute — dropping packages from shared manifests/lockfiles (`package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`), breaking or narrowing public/external APIs (including exported optional parameters), altering active fault-path behavior (e.g., removing an unsafe non-idempotent retry), or authoring destructive DB migrations unless explicitly authorized.

## The Decision Gate

**Altitude check:** Before trimming a local branch, flag, or bandaid, step up one level for an enclosing dual path, shallow wrapper, or split owner; report out-of-scope redesigns as Proposals without expanding scope.

Route every candidate through four steps to one verdict: **`Delete`**, **`Replace with Native`**, **`Collapse / Converge`**, or **`Keep Load-Bearing`**.

```text
1. CHESTERTON'S FENCE, CONSUMERS & PRESERVATION CONSTRAINTS
   Reconstruct WHY it exists (callers, tests, comments/ADRs, git history, failure modes).
   Consumers: Active (live prod, CI, build) | Support-only (mock tests, unused wrappers, dead
              scripts) | Uncertain (possible external/wire/DB/reflection/IaC/env).
   Check Hazards #1–#6.
   ├── Consumers of this candidate are Uncertain, OR rationale/behavior is unexplained and a
   │   specific plausible Hazard (#1–#6) cannot be falsified?
   │   └── KEEP LOAD-BEARING (Keep + Flag; vague "might be needed" fails — clear the fence
   │       when consumers are closed/inspectable and behavior is understood)
   └── Otherwise: record known real invariants from Hazards #1–#6 as Preservation Constraints
       (do not freeze the shell prematurely) ──▶ Step 2

2. LIVE CONSUMER & DELETION TEST
   Deleting it breaks zero requirements, loses zero Preservation Constraints, and scatters zero
   invariants across Active callers? (e.g., Active = 0 or Support-only)
   ├── YES ──▶ DELETE
   └── NO  ──▶ Step 3

3. NATIVE-FIRST GATE (stdlib / language / DB / platform → installed dep, repo's actual version)
   Native primitive or installed dep gives equal/stronger failure, timeout, and cancellation
   semantics while keeping all Preservation Constraints without caller scattering?
   ├── YES ──▶ REPLACE WITH NATIVE (Hard Rule #4 for manifest/lockfile drops)
   └── NO  ──▶ Step 4

4. DEEP MODULE & DECOMPLECTING GATE (Ousterhout + Hickey)
   (a) Shallow shell (Relocate-then-Collapse): pass-through layer, mock-only interface (1 prod
       impl, no external wall), zero-translation adapter, lockstep stereotype split, or 1-caller
       fragment. Can it inline into its surviving owner while relocating any Preservation
       Constraint into that single owner with identical external names, order, and semantics?
   (b) Split Truth (Rule of 2 vs. Hickey Anti-DRY): 2+ copies or shadow state of the same
       domain invariant (same owner & reason to change) → converge onto one owner. Do not merge
       similar code serving independent domain policies or lifecycles (even at 3+, never via
       mode-flag matrices or utils dumping grounds; share only policy-free primitives lacking
       in stdlib).
   ├── Passes (a) or (b) and keeps failure paths readable ──▶ COLLAPSE / CONVERGE
   └── Hides real policy/state/recovery behind a narrow seam, guards an external dependency
       wall, or relocation/merging scatters invariants or entangles policies ──▶ KEEP LOAD-BEARING
```

## Top-Down Over-Engineering Sweep (`L1 → L6`)

Sweep `L1 → L6` (`git log` hotspots may order a broad survey, never filter out dormant layers). A smell or zero grep hits is **not** deletion authority — every candidate must pass the Gate.

| Level | Accidental Complexity | Load-Bearing Twin — Keep |
| --- | --- | --- |
| **L1. Runtime & Config** | Speculative caches, queues, buses, workers; custom retries/locks duplicating platform or unsafe on non-idempotent ops; dead/constant flags & knobs. | Measured hot-path/rate-limit cache; bounded backpressure semaphore/queue; idempotent external retry budget; active runbook/IaC kill-switch. |
| **L2. Modules & Boundaries** | Verbatim pass-through layers; lockstep stereotype splits (`types`/`validators`/`mappers`/`helpers`); dual paths, post-cutover shims, unused re-exports; Split Truth. | Thin DB tx, RLS session, or cross-aggregate atomicity owner; external dependency wall; dual path serving rolling-deploy or v1 traffic. |
| **L3. Types & Interfaces** | Mock-only interfaces/traits/ABCs (1 prod impl, no external wall); invariant-free 1:1 DTOs/wrappers; zero-translation adapter chains; 1-impl registries/factories; builder/DI ceremony. | 1-impl adapter on external seam (DB, S3, network, clock); DTO stripping internal/PII/secret fields; newtype enforcing admission or redaction. |
| **L4. Dependencies & Wrappers** | Thin wrappers re-exposing stdlib/HTTP/DB/logging without invariants; overlapping libs duplicating native primitives; homegrown parsers/pools/UUID/cron. | Adapter normalizing driver errors, timeouts, or auth headers at one seam; wrapper isolating a verified runtime/stdlib bug. |
| **L5. Build, CI, Scripts & Tests** | Scripts wrapping native CLIs (`cargo`, `go`, `pnpm`, `pytest`, `tofu`); unit/mock/grep tests on scripts, CI, infra, or helpers; mock-choreography tests asserting internal calls. | Thin script closing a real multi-step CI/operator gap native CLI cannot express; external-seam contract/integration tests (preserve or re-target). |
| **L6. Functions, Flow & State** | Manually synced shadow state; internal re-validation of proven types; dead branches/fallbacks; dead or mode-branching boolean flags; 1-caller fragments. | Fail-closed validation at an untrusted external boundary; explicit verbose error/cancellation flow (no code-golf); look-alike independent domain policies. |

## Removal Hazards (`#1–#6`)

Check before cutting; carry confirmed surviving invariants into Gate Step 1 as Preservation Constraints:

1. **Wire, Serialization & Persistence (`old-writer ↔ new-reader`):** Implicit bindings (`json`/`serde`/protobuf/GraphQL/ORM); "unused" fields/variants still in live DB rows, queues, caches, or rolling deploys; collapsing a DTO exposing internal/PII/secret fields.
2. **Dynamic Discovery, Reflection & External Config:** DI/module scanning, `init()`, metaclasses/`__init_subclass__`, macros, dynamic `import()`, string-dispatched handlers, or env/config keys from external IaC/Helm/CI.
3. **Fail-Closed Trust Boundaries & Redaction:** AuthN/AuthZ, tenant, rate-limit, CSRF, or body-size checks looking redundant downstream — reordering risks 403/404 oracles or DoS amplification; wrappers redacting secrets/PII in logs or `Debug`/`__repr__`/`toJSON`.
4. **Concurrency, Cancellation, Transactions & Lifetimes:** Locks, bounded semaphores/queues, singleflight, deadlines/cancellation, defensive copies/aliasing across async handoffs, in-flight quiescence and late-callback teardown, idempotency keys, optimistic lock versions, and DB tx or pool/RLS session owners.
5. **Observability & Operational Contracts:** Metric/label names, trace spans, structured log keys, error codes, `/healthz`/`/readyz` probes, and panic-recovery/audit middleware used by alerts or SLOs (relocate identically into the surviving owner, or keep).
6. **Lifecycle, Init & Shutdown Ordering:** Import-time side effects, lazy/once init breaking cycles or duplicate calls, graceful drain and flush-before-close ordering.

## Execution & Verification Protocol

1. **Top-Down Sweep & Gate:** Walk `L1 → L6` from entrypoints inward using Altitude, the Gate, and Hazards #1–#6. **Diagnostic Audit stops here and reports** (no edits, builds, or mutating tests).
2. **Baseline, Worktree Safety & Characterization-First (Surgical Mode, Before First Edit):**
   - For non-trivial seams, state the current external contract in 2–4 lines (inputs, outputs, side effects, preserved public names). Run native build/typecheck and seam tests; record pre-existing failures separately from regressions.
   - **Weak or mock-only coverage:** Before cutting an untested or mock-only seam, add a focused external-seam characterization or differential test (capturing pre-edit outputs across boundary inputs to compare post-edit) passing before and after; if tests cannot run, downgrade to a Proposal.
   - On rollback, revert only your own hunks — never `git restore` or `git checkout --` dirty files with unrelated user edits.
3. **One Theme per Pass & Atomic Zero Residue:** Apply one coherent seam or theme per verified pass rather than entangling unrelated levels in one unverified batch; keep a cut only when behavior and checks stay equal or stronger with fewer moving parts (**simpler wins**). Within each cut, delete its full footprint atomically — orphaned types, DTOs, aliases, re-exports, mock-only interfaces, mocks, test hooks, dead flags/keys (after Hazards #1–#2), empty files, and stale comments. **Replace, don't layer:** delete white-box delegation/mock-choreography tests; preserve or re-target observable-contract assertions onto the surviving seam.
4. **Equivalence Proof & `dropped-rule` Audit:**
   - Run native build/typecheck, static checks, and external-seam tests (native validators for scripts/CI/infra). Never weaken assertions, skip tests, or add mocks to pass. If a check appears wrong, flaky, or unreachable—or a rule blocks the cut—stop and report the block or downgrade to a Proposal instead of working around it.
   - Whole-repo grep (source, tests, configs, CI, IaC, OpenAPI/proto, docs) for every removed symbol, env var, config key, metric, and error code.
   - **`dropped-rule` diff audit:** check every removed branch, guard, condition, and error mapping in the diff — must be dead, superseded by a stronger native primitive/owner, or explicitly authorized by the user, never silently dropped.
   - Separate directly verified checks from **Unverified** items (cross-repo callers, live DB rows, external alerts, unrunnable suites).

## Report Format

- **Verdict & Scope** — `Audit` or `Applied`, target scope, and verdict (including *"Already simple and load-bearing — no changes needed"*).
- **Simplifications (`L1 → L6`)** — `| # | Location | Level | Verdict | Gate rationale & hazards cleared |`. *Omit when "Already simple".*
- **Kept — Load-Bearing (Required)** — preserved mechanisms with the invariant, Chesterton evidence, or Hickey independence that saved each (plus unexplained fences with plausible hazards or `Uncertain` consumers as Open Questions).
- **Zero Residue & Proposals** — atomic cleanup removed, plus downgraded weak-coverage items, out-of-scope Altitude root causes, and Hard Rule #4 proposals. *Omit if empty.*
- **Verification & Unverified** — baseline/post-edit commands (or static/grep evidence in Audit mode), whole-repo grep, `dropped-rule` check, and explicit Unverified list.
