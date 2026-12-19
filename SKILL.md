---
name: deep-simplify
description: Audit code or architecture for accidental complexity and safely subtract it while proving equivalence.
disable-model-invocation: true
license: MIT
---

# Deep Simplify

Subtract accidental complexity across runtime mechanisms, modules, types, dependencies, tooling, and control flow while preserving external contracts.

Complexity bears the burden of proof; deletion bears the burden of safety. **"Already simple and load-bearing — no changes needed"** is a first-class outcome.

## Vocabulary

Use these terms consistently across exploration, verdicts, and reports:

- **Seam:** The external boundary callers and tests cross.
- **Invariant:** A real contract, ordering constraint, failure mode, or operational guarantee that must hold after a cut.
- **Load-bearing:** Code or machinery whose removal breaks a requirement, drops an invariant, or scatters complexity across active callers.
- **Shallow shell:** A pass-through layer, mock-only interface (one production implementation, no external seam), zero-translation adapter, lockstep stereotype split, or single-caller fragment.
- **Chesterton's Fence:** The reconstructed reason a mechanism exists, drawn from callers, tests, git history, ADRs, and failure modes.

## Process

### 1. Choose mode and boundaries

- **Read-only verbs alone** (`audit`, `inspect`, `plan`): complete Steps 2–3 and report; stop before any edits, builds, or mutating commands.
- **Narrow target** (diff, PR, or focused slice with runnable tests): complete Steps 2–3, then execute Surgical mode in Step 4.
- **Broad target** (module, subsystem, whole repo, or unrunnable tests): complete Steps 2–3 as a read-only audit and confirm the target slice with the user before entering Surgical mode. On a clean tree with no target, ask the user for scope.
- **Proposal-only cuts:** Report the following as Proposals requiring explicit user confirmation rather than editing unilaterally: dropping packages from shared dependency manifests or lockfiles, breaking or narrowing public/external APIs (including exported optional parameters), altering active fault-path behavior (such as removing an unsafe non-idempotent retry), or authoring destructive schema migrations.

### 2. Sweep top-down and reconstruct context

- Read repo ADRs, domain glossaries (`GLOSSARY.md`), and documented coding standards first. Treat documented architectural decisions as load-bearing; flag an ADR conflict only when concrete friction warrants proposing to reopen it.
- For a broad module or long session, dispatch a subagent with a **fresh context window** (passing the target scope plus the Top-Down Layers and Removal Hazards below) to trace entrypoints inward and gather evidence (callers, tests, git history, configs, IaC). Use `git log` hotspots to order a broad survey while still inspecting cold, dormant layers for dead shims and zombie flags.
- Sweep top-down through the layers below — from runtime mechanisms and architecture down to local control flow. Before trimming a local branch, flag, or bandaid, zoom out one level for an enclosing dual path, shallow shell, or split owner; report out-of-scope root causes as Proposals without widening scope.
- *Done when:* every entrypoint in scope is traced across all layers, and every candidate has concrete consumer evidence — **Active** (live production, CI, build), **Support-only** (mock tests, unused wrappers, dead scripts), or **Uncertain** (possible external, wire, DB, reflection, IaC, or env consumers) — plus a reconstructed Chesterton's Fence.

### 3. Route every candidate through the Gate

Limit scope to subtraction: every cut must eliminate at least one concept, state, branch, layer, or dependency. *"It's already there"*, *"clean architecture"*, *"tests mock it"*, and *"might need a second implementation"* carry zero weight on their own; equally, zero grep hits alone never proves code is unused. Route every candidate in order to one verdict:

1. **Chesterton's Fence & Hazards:** Check the Removal Hazards below against the reconstructed fence and consumers. If consumers are **Uncertain**, or behavior is unexplained and a plausible hazard cannot be falsified → **`Keep (Flagged)`** (state what evidence would clear the fence; vague *"might be needed"* fails when consumers are inspectable and behavior is understood). Otherwise record the candidate's real invariants and continue.
2. **Deletion Test:** If removing it breaks zero requirements, loses zero invariants, and scatters zero logic across active callers (for example, zero active callers or support-only consumers) → **`Delete`**.
3. **Native-First:** If a language, stdlib, database, or platform primitive — or an already-installed dependency at the repo's actual version — provides equal or stronger failure, timeout, and cancellation semantics while keeping every invariant intact without scattering callers → **`Replace with Native`** (manifest/lockfile drops stay **Proposal-only**).
4. **Deepen & Converge:**
   - *Shallow shell (relocate-then-collapse):* inline it into its surviving owner when every real invariant (metrics, transactions, auth, error mapping) moves intact into that single owner with identical external names, ordering, and semantics, keeping failure paths readable → **`Collapse`**.
   - *Duplicated invariant:* converge two or more copies or shadow state enforcing the same invariant for the same owner → **`Converge`**. Keep independent domain policies separate even when their code looks identical (share only policy-free primitives missing from stdlib).
   - Otherwise (hides real policy, state, or recovery behind a narrow seam; guards an external dependency seam; or collapsing scatters invariants or entangles policies) → **`Keep`**.

*Done when:* every candidate carries one verdict backed by named invariants, hazards cleared, or concrete Chesterton evidence.

### 4. Execute (Surgical only) and report

If editing, read [`SURGICAL.md`](SURGICAL.md) and complete every execution and verification gate before reporting.

Present a concise report covering:

- **Verdict & Scope** — `Audit` or `Applied`, target scope, and overall verdict (including *"Already simple and load-bearing — no changes needed"*).
- **Simplifications** — ordered top-down with location, verdict, invariants preserved, and hazards cleared. *(Omit when already simple.)*
- **Kept — Load-Bearing (Required)** — preserved mechanisms with the invariant, Chesterton evidence, or policy independence that saved each, plus any `Keep (Flagged)` items as Open Questions. *(In Audit mode, if the user rejects a candidate for a non-obvious load-bearing reason, offer to record a short Chesterton comment or ADR so future reviews do not re-suggest it.)*
- **Proposals & Residue** — proposal-only cuts, untestable seams, out-of-scope root causes, and (when applied) atomic cleanup removed. *(Omit if empty.)*
- **Verification & Unverified** — checks run (or static evidence in Audit), whole-repo search and independent diff-audit outcomes, and an explicit list of what remains unverified (cross-repo callers, live DB rows, external alerts, unrunnable suites).

## Top-Down Layers

| Layer | Accidental Complexity | Load-Bearing Twin (Keep) |
| --- | --- | --- |
| **Runtime & Config** | Speculative caches, queues, buses, or workers; custom retries or locks duplicating the platform or unsafe on non-idempotent ops; dead or constant flags and knobs. | Measured hot-path or rate-limit cache; bounded backpressure mechanism; idempotent external retry budget; active runbook or IaC kill-switch. |
| **Modules & Boundaries** | Verbatim pass-through layers; lockstep stereotype splits (`types`/`validators`/`mappers`/`helpers`); post-cutover shims, dead dual paths, unused re-exports; duplicated invariants. | Transaction or cross-aggregate atomicity owner; dual path serving active rolling deploys or supported legacy traffic. |
| **Types & Interfaces** | Mock-only interfaces (one prod impl, no external seam); invariant-free 1:1 DTOs or wrappers; zero-translation adapter chains; single-impl registries, factories, or DI/builder ceremony. | Single-impl adapter isolating an external seam (DB, network, storage, clock); DTO enforcing redaction or boundary projection; newtype enforcing admission invariants. |
| **Dependencies & Wrappers** | Thin wrappers re-exposing stdlib, HTTP, DB, or logging without adding invariants; overlapping libraries duplicating native primitives; homegrown parsers, pools, UUID, or cron. | Adapter normalizing driver errors, timeouts, or auth headers at one seam; wrapper isolating a verified runtime or stdlib bug. |
| **Build, CI, Scripts & Tests** | Wrapper scripts around native build, test, or IaC CLIs; unit, mock, or grep tests on scripts, CI, infra, or internal helpers; mock-choreography tests asserting internal call sequences. | Thin script closing a real multi-step CI or operator gap native CLIs cannot express; external-seam contract and integration tests. |
| **Functions, Flow & State** | Manually synced shadow state; internal re-validation of already-proven types; dead branches or fallbacks; dead or mode-branching boolean flags; single-caller fragments. | Fail-closed validation at an untrusted external seam; explicit readable error or cancellation flow; visually similar but independent domain policies. |

## Removal Hazards

Check every candidate against these six failure classes during the Gate; record confirmed invariants before cutting:

1. **Wire, serialization & persistence (`old-writer ↔ new-reader`):** Implicit wire or ORM bindings; "unused" fields or enum variants still present in live DB rows, queues, caches, or rolling deploys; collapsing a DTO in a way that exposes internal, PII, or secret fields.
2. **Dynamic discovery & external config:** Runtime DI or module scanning, init hooks, reflection, macros, string-dispatched handlers, or env/config keys injected from external IaC, CI, or orchestration manifests.
3. **Fail-closed trust boundaries & redaction:** AuthN/AuthZ, tenant isolation, rate-limit, CSRF, or body-size checks that look redundant downstream (reordering risks `403`/`404` oracles or DoS amplification); wrappers redacting secrets or PII in logs and debug or serialization hooks.
4. **Concurrency, transactions & lifetimes:** Locks, bounded semaphores/queues, singleflight, deadlines/cancellation, defensive copies preventing aliasing across async handoffs, in-flight quiescence and late-callback teardown, idempotency keys, optimistic lock versions, and DB transaction or pooled/RLS session owners.
5. **Observability & operational contracts:** Metric and label names, trace spans, structured log keys, error codes, health/readiness probes, and panic-recovery or audit middleware wired to alerts or SLOs (relocate identically into the surviving owner, or keep).
6. **Lifecycle, init & shutdown ordering:** Import-time side effects, lazy/once initialization preventing import cycles or duplicate setup, and graceful drain or flush-before-close ordering.
