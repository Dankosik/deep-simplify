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

Use these terms consistently:

- **Seam:** External boundary callers and tests cross.
- **Invariant:** Contract, ordering constraint, failure mode, or operational guarantee that must hold after a cut.
- **Load-bearing:** Code whose removal breaks a requirement, drops an **invariant**, or scatters logic across active callers.
- **Shallow:** Indirection whose surface nearly matches what it hides, adding no real **invariant** or external **seam**.
- **Chesterton's Fence:** Reconstructed reason a mechanism exists (callers, tests, git history, ADRs, failure modes).

## Process

### 1. Pin scope and mode

Every run completes Steps 2–3. Mode sets Step 4:

- **Audit** (read-only request, broad target such as a module/subsystem/repo, or unrunnable tests): stop at the Audit report; do not edit, build, or run mutating commands. Enter Surgical mode only after the user confirms a slice.
- **Surgical** (narrow diff, PR, or focused slice with runnable tests and edit intent): proceed to [`SURGICAL.md`](SURGICAL.md).

**Proposal-only boundaries** (never edit unilaterally): manifest or lockfile removals, breaking or narrowing public APIs (including exported optional parameters), altering active fault-path behavior (such as removing a non-idempotent retry), destructive schema migrations, untestable **seams**, or out-of-scope root causes.

*Done when:* target scope and mode are fixed. On a clean tree or ambiguous scope, ask before Step 2.

### 2. Sweep top-down and reconstruct context

- Read repo ADRs, `GLOSSARY.md`, and coding standards first. Treat ADRs as **load-bearing**; flag a conflict only when concrete friction warrants reopening one.
- Sweep top-down through **Top-Down Layers**. On broad scopes, order by `git log` hotspots while still inspecting cold layers for dead shims and zombie flags.
- Before trimming a local branch, flag, or bandaid, zoom out one level for an enclosing dual path, **shallow** layer, or split owner.
- For a broad scope or long session, dispatch a **fresh-context** subagent with the target scope plus **Top-Down Layers** and **Removal Hazards** in full (omit Surgical instructions): *"Trace every entrypoint top-down across all six layers. For each candidate, return file:line locations, concrete consumers (call sites, tests, configs, CI, IaC, or the repo-wide search that found none), git/ADR/test provenance for its Chesterton's Fence, and any Removal Hazard surface that cannot be ruled out."*

*Done when:* every entrypoint is traced across all six layers, and every candidate has cited consumer evidence, **Chesterton's Fence** provenance, and an explicit check of external or dynamic consumers.

### 3. Route every candidate through the Gate

Subtract only: every cut eliminates a concept, state, branch, layer, or dependency. Retention requires a real **invariant** or live external **seam**; deletion requires consumer evidence beyond grep. Route every candidate in order:

1. **Chesterton's Fence & Hazards:** Check **Removal Hazards** against the fence and consumers. If external or dynamic consumers stay uncertain, or a plausible hazard cannot be falsified -> **`Keep (Flagged)`** with the exact evidence needed to clear it. Otherwise record confirmed **invariants**.
2. **Deletion Test:** Not **load-bearing** (no live consumers beyond mocks or dead wrappers) -> **`Delete`**.
3. **Native-First:** Language, stdlib, DB, platform, or installed dep at repo version matches or strengthens every **invariant** (failure, timeout, cancellation) without scattering callers -> **`Replace with Native`**.
4. **Deepen & Converge:**
   - **Shallow** indirection whose **invariants** (transactions, auth, metrics, error mapping) relocate intact into one owner with identical external semantics and readable failure paths -> **`Collapse`**.
   - Duplicate copies or shadow state for the same owner's **invariant** -> **`Converge`**. Keep independent domain policies separate (share only policy-free primitives missing from stdlib).
   - Otherwise (**load-bearing**) -> **`Keep`**.

*Done when:* every candidate has one verdict backed by cited **invariants**, cleared hazards, or **Chesterton's Fence** evidence.

### 4. Report or execute

- **Surgical mode (when cuts exist):** read [`SURGICAL.md`](SURGICAL.md) and finish execution, verification, diff audit, and reporting there.
- **Audit mode (or when nothing earns a cut):** present a concise report and stop:
  - **Verdict & Scope:** `Audit`, scope, and verdict.
  - **Simplifications:** ordered top-down (`file:line`, verdict, **invariants** preserved, hazards cleared). Omit if none.
  - **Top Recommendation:** on broad audits with multiple candidates, pick the single highest-leverage, lowest-risk slice to cut first and ask which slice (if any) to enter Surgical mode on.
  - **Kept (Load-Bearing):** preserved mechanisms with the **invariant**, **Chesterton's Fence**, or policy independence that saved each, plus `Keep (Flagged)` items as Open Questions.
  - **Proposals:** cuts hitting Step 1's Proposal-only boundaries. Omit if empty.
  - **Evidence & Unverified:** static evidence checked and what remains unverified (cross-repo callers, live DB rows, external alerts, unrunnable suites).

If the user rejects a candidate for a non-obvious **load-bearing** reason, offer to record a short Chesterton comment or ADR.

## Top-Down Layers

| Layer | Accidental Complexity | Load-Bearing Twin (Keep) |
| --- | --- | --- |
| **Runtime & Config** | Speculative caches, queues, buses, workers; custom retries/locks duplicating the platform or unsafe on non-idempotent ops; dead or constant flags. | Measured hot-path/rate-limit cache; bounded backpressure; idempotent external retry budget; active runbook/IaC kill-switch. |
| **Modules & Boundaries** | Pass-through layers; anemic `types`/`validators`/`mappers`/`helpers` splits changing in lockstep; post-cutover shims, dead dual paths, unused re-exports; duplicated **invariants**. | Transaction or cross-aggregate atomicity owner; dual path serving active rolling deploys or supported legacy traffic. |
| **Types & Interfaces** | Mock-only interfaces (one prod impl, no external **seam**); invariant-free 1:1 DTOs or zero-translation adapters; single-impl registries, factories, DI/builder ceremony. | Single-impl adapter isolating an external **seam** (DB, network, storage, clock); redacting/projecting DTO; admission-enforcing newtype. |
| **Dependencies & Wrappers** | Thin wrappers re-exposing stdlib, HTTP, DB, or logging with no new **invariants**; overlapping or homegrown libraries duplicating native primitives or installed deps. | Adapter normalizing driver errors, timeouts, or auth headers at one **seam**; wrapper isolating a verified runtime/stdlib bug. |
| **Build, CI, Scripts & Tests** | Wrapper scripts around native build/test/IaC CLIs; unit/mock/grep tests on scripts, CI, infra, or internal helpers; mock-choreography tests asserting call sequences. | Thin script closing a multi-step CI/operator gap native CLIs cannot express; external-**seam** contract and integration tests. |
| **Functions, Flow & State** | Manually synced shadow state; internal re-validation of proven types; dead branches or mode-branching boolean flags; single-caller fragments. | Fail-closed validation at an untrusted external **seam**; readable error/cancellation flow; visually similar independent domain policies. |

## Removal Hazards

1. **Wire, serialization & persistence (`old-writer <-> new-reader`):** Implicit wire/ORM bindings; "unused" fields or enum variants still in live DB rows, queues, caches, or rolling deploys; collapsing a DTO so internal, PII, or secret fields leak.
2. **Dynamic discovery & external config:** Runtime DI or module scanning, init hooks, reflection, macros, string-dispatched handlers, or env/config keys injected from external IaC, CI, or orchestration manifests.
3. **Fail-closed trust boundaries & redaction:** AuthN/AuthZ, tenant isolation, rate-limit, CSRF, or body-size checks that look redundant downstream (reordering risks `403`/`404` oracles or DoS amplification); wrappers redacting secrets/PII in logs, debug, or serialization hooks.
4. **Concurrency, transactions & lifetimes:** Locks, bounded semaphores/queues, singleflight, deadlines/cancellation, defensive copies avoiding aliasing across async handoffs, in-flight quiescence and late-callback teardown, idempotency keys, optimistic lock versions, DB transaction or pooled/RLS session owners.
5. **Observability & operational contracts:** Metric/label names, trace spans, structured log keys, error codes, health/readiness probes, and panic-recovery or audit middleware wired to alerts or SLOs (relocate identically into the surviving owner, or keep).
6. **Lifecycle, init & shutdown ordering:** Import-time side effects, lazy/once init preventing import cycles or duplicate setup, and graceful drain or flush-before-close ordering.
