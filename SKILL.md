---
name: deep-simplify
description: Audit code or architecture for accidental complexity and safely subtract it while proving equivalence.
disable-model-invocation: true
license: MIT
---

# Deep Simplify

Subtract accidental complexity top-down while preserving external contracts.

Complexity bears the burden of proof; deletion bears the burden of safety. **"Already simple and load-bearing: no changes needed"** is a first-class outcome.

## Vocabulary

- **Seam:** External interface callers and tests cross. _Avoid:_ "boundary" when you mean a testable interface.
- **Invariant:** Contract, ordering constraint, failure mode, or operational guarantee that must hold after a cut.
- **Locality:** Concentration of change, logic, and verification in one owner rather than scattered across callers.
- **Load-bearing:** Code whose removal breaks a requirement, drops an **invariant**, or hurts **locality**.
- **Shallow:** Indirection whose surface nearly matches what it hides, adding no real **invariant** or external **seam**.
- **Chesterton's Fence:** Reconstructed reason a mechanism exists (callers, tests, git history, ADRs, failure modes).
- **One-way door:** Cut that is hard to reverse or crosses external compatibility/trust surfaces: manifest or lockfile removals, breaking or narrowing public APIs (including exported optional parameters), altering active fault-path behavior (such as removing a non-idempotent retry), destructive schema migrations, untestable **seams**, or out-of-scope root causes.

## Process

### 1. Pin scope and mode

- **Audit** (read-only request, broad target such as a module/subsystem/repo, or unrunnable tests): use read-only inspection only; stop at the Audit report and never edit, build, or run mutating commands. Enter Surgical mode only after the user confirms a slice.
- **Surgical** (narrow diff, PR, or focused slice with runnable tests and edit intent): after Steps 2–3, execute and verify surviving cuts.

Record **one-way doors** as **Proposals** in the report; apply only reversible **two-way door** cuts within scope unilaterally.

*Done when:* target scope and mode are fixed. Look up repo facts yourself; ask the user only on a clean tree or genuinely ambiguous scope.

### 2. Sweep top-down and reconstruct context

- Read repo ADRs, `GLOSSARY.md`, and coding standards first. Treat ADRs as **load-bearing**; flag a conflict only when concrete friction warrants reopening one.
- Sweep top-down through **Top-Down Layers**. On broad scopes, order by `git log` hotspots while still inspecting cold layers for dead shims and zombie flags.
- Before trimming a local branch, flag, or bandaid, zoom out one level for an enclosing dual path, **shallow** layer, or split owner.
- Unless the target is a small single-file diff, dispatch a discovery subagent **started with a fresh context window**. Pass the target scope plus **Top-Down Layers** and **Removal Hazards** pasted in full (the subagent has no other access to this skill):

  > Discovery only: return evidence-backed candidates; triage happens after you report. Trace every entrypoint top-down across all six layers. For each candidate, return `file:line`, concrete consumers across code, tests, configs, CI, and IaC (or the repo-wide search that found none), git/ADR/test provenance for its **Chesterton's Fence**, and any **Removal Hazard** surface that cannot be ruled out.

  *(Without subagents, run this sweep directly.)*

*Done when:* every entrypoint is traced across all six layers, and every candidate has cited consumer evidence, **Chesterton's Fence** provenance, and a **Removal Hazards** check.

### 3. Route every candidate through the Gate

Subtract only: every cut eliminates a concept, state, branch, layer, or dependency. Route every candidate in order:

1. **Chesterton's Fence & Hazards:** Check **Removal Hazards** against the fence and consumers. If external or dynamic consumers stay uncertain, or a plausible hazard cannot be falsified -> **`Keep (Flagged)`** with the exact evidence needed to clear it. Otherwise record confirmed **invariants**.
2. **Deletion Test:** Not **load-bearing** (no live consumers beyond mocks or dead wrappers) -> **`Delete`**.
3. **Native-First:** Language, stdlib, DB, platform, or installed dep at repo version matches or strengthens every **invariant** while preserving **locality** -> **`Replace with Native`**.
4. **Deepen & Converge:**
   - **Shallow** indirection whose **invariants** relocate intact into one owner with identical external semantics and readable failure paths -> **`Collapse`**. Collapse in-process and local-substitutable deps directly; keep one thin adapter only at true external or network **seams**.
   - Duplicate copies or shadow state for the same owner's **invariant** -> **`Converge`**. Keep independent domain policies separate (share only policy-free primitives missing from stdlib).
   - Otherwise (**load-bearing**) -> **`Keep`**.

*Done when:* every candidate has one verdict backed by cited **invariants**, cleared hazards, or **Chesterton's Fence** evidence.

### 4. Report or execute

- **Surgical mode (when cuts survive Step 3):** read [`SURGICAL.md`](SURGICAL.md) and finish execution, verification, diff audit, and reporting there.
- **Audit mode (or when nothing earns a cut):** present a concise report and stop:
  - **Verdict & Scope:** `Audit`, scope, and verdict.
  - **Simplifications:** ordered top-down (`file:line`, verdict, **invariants** preserved, hazards cleared; add a tiny before/after call-tree or file-tree sketch for multi-file `Collapse`/`Converge`). Omit if none.
  - **Top Recommendation:** on broad audits with multiple candidates, pick the single highest-leverage **two-way door** slice to cut first and ask which slice (if any) to enter Surgical mode on (suggesting a fresh session if context is heavy).
  - **Kept (Load-Bearing):** preserved mechanisms with the **invariant**, **Chesterton's Fence**, or policy independence that saved each, plus `Keep (Flagged)` items as Open Questions framed with a recommended answer (worded so "yes" accepts it).
  - **Proposals:** cuts hitting **one-way doors**. Omit if empty.
  - **Evidence & Unverified:** static evidence checked and what remains unverified (cross-repo callers, live DB rows, external alerts, unrunnable suites).

If the user rejects a candidate for a non-obvious **load-bearing** reason that a future sweep would otherwise re-suggest, offer to record a short Chesterton comment or ADR (skip ephemeral or self-evident reasons).

## Top-Down Layers

| Layer | Accidental Complexity | Load-Bearing Twin (Keep) |
| --- | --- | --- |
| **Runtime & Config** | Speculative caches, queues, buses, workers; custom retries/locks duplicating the platform or unsafe on non-idempotent ops; dead or constant flags. | Measured hot-path/rate-limit cache; bounded backpressure; idempotent external retry budget; active ops/runbook kill-switch. |
| **Modules & Layers** | Pass-through layers; anemic `types`/`validators`/`mappers`/`helpers` splits changing in lockstep; post-cutover shims, dead dual paths, unused re-exports; duplicated **invariants**. | Atomicity owner (transaction or cross-aggregate); dual path serving active rolling deploys or supported legacy traffic. |
| **Types & Interfaces** | Mock-only interfaces (one prod impl, no external **seam**); invariant-free 1:1 DTOs or zero-translation adapters; single-impl registries, factories, DI/builder ceremony. | Single-impl adapter isolating an external **seam** (DB, network, storage, clock); projecting DTO; admission-enforcing newtype. |
| **Dependencies & Wrappers** | Thin wrappers re-exposing stdlib, HTTP, DB, or logging with no new **invariants**; overlapping or homegrown libraries duplicating native primitives or installed deps. | Adapter normalizing driver errors, timeouts, or auth headers at one **seam**; wrapper isolating a verified runtime/stdlib bug. |
| **Build, CI, Scripts & Tests** | Wrapper scripts around native build/test/IaC CLIs; unit/mock/grep tests on scripts, CI, infra, or internal helpers; mock-choreography tests asserting call sequences. | Thin script closing a multi-step CI/operator gap native CLIs cannot express; external-**seam** contract and integration tests. |
| **Functions, Flow & State** | Manually synced shadow state; internal re-validation of proven types; dead branches or mode-branching boolean flags; single-caller fragments. | Validation at an untrusted external **seam**; readable error/cancellation flow; visually similar independent domain policies. |

## Removal Hazards

1. **Wire, serialization & persistence (`old-writer <-> new-reader`):** Implicit wire/ORM bindings; "unused" fields or enum variants still in live DB rows, queues, caches, or rolling deploys; collapsing a DTO so internal, PII, or secret fields leak.
2. **Dynamic discovery & external config:** Runtime DI or module scanning, init hooks, reflection, macros, string-dispatched handlers, or env/config keys injected from external IaC, CI, or orchestration manifests.
3. **Fail-closed trust checks & redaction:** AuthN/AuthZ, tenant isolation, rate-limit, CSRF, or body-size checks that look redundant downstream (reordering risks `403`/`404` oracles or DoS amplification); wrappers redacting secrets/PII in logs, debug, or serialization hooks.
4. **Concurrency, transactions & lifetimes:** Locks, bounded semaphores/queues, singleflight, deadlines/cancellation, defensive copies avoiding aliasing across async handoffs, in-flight quiescence and late-callback teardown, idempotency keys, optimistic lock versions, DB transaction or pooled/RLS session owners.
5. **Observability & operational contracts:** Metric/label names, trace spans, structured log keys, error codes, health/readiness probes, and panic-recovery or audit middleware wired to alerts or SLOs (relocate identically into the surviving owner, or keep).
6. **Lifecycle, init & shutdown ordering:** Import-time side effects, lazy/once init preventing import cycles or duplicate setup, and graceful drain or flush-before-close ordering.
