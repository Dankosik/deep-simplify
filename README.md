# deep-simplify

A language-agnostic, user-invoked skill for auditing existing code and architecture for over-engineering and safely subtracting accidental complexity — from runtime mechanisms and layers down to control flow — while preserving external contracts and proving behavioral equivalence.

**Complexity bears the burden of proof; deletion bears the burden of safety. "Already simple and load-bearing — no changes needed" is a first-class outcome.**

## Why this exists

AI coding agents (and brownfield codebases) fail in two opposite directions when asked to "simplify":

1. **Cosmetic timidity:** Diff-polishers like `/simplify` or style cleanups rename variables, flatten an `if`, or tidy imports while leaving the real architectural fat untouched — speculative caches and queues, 4-layer pass-through onions, mock-only interfaces, custom wrappers over stdlib, dead feature flags, and wrapper scripts around native CLIs.
2. **Destructive simplification & over-DRY:** Aggressive "cleanups" blindly delete Chesterton's Fences — breaking `old-writer ↔ new-reader` wire compatibility, reordering fail-closed auth checks, collapsing transaction boundaries, silently dropping uncovered edge-case guards, or merging visually similar but independent domain policies into flag-driven shared helpers.

Meanwhile, read-only architecture reviewers diagnose problems without executing the cut, cleaning up orphaned residue, or proving equivalence against real tests.

`deep-simplify` closes both gaps in two compact, self-contained Markdown files (`SKILL.md` for audit and triage, and `SURGICAL.md` loaded progressively only when editing — zero scripts, zero dependencies):

- **Top-down six-layer sweep** (Runtime & Config → Modules & Layers → Types & Interfaces → Dependencies & Wrappers → Build/CI/Scripts/Tests → Functions & State), pairing every over-engineering smell with its **load-bearing twin**, while respecting repo ADRs, `GLOSSARY.md`, and coding standards.
- **Four-step falsifiable Decision Gate** grounded in Chesterton's Fence, the Deletion Test, Native-First reuse, Ousterhout's Deep Modules (with **relocate-then-collapse** and dependency-aware seam discipline so a single metric or transaction doesn't freeze a bloated wrapper), and Hickey's Decomplecting (converging duplicated invariants at 2 while keeping independent domain policies separate).
- **6-class Removal Hazards checklist**, tight **red-capable** characterization and differential-test safety for weak or mock-only coverage, **one-theme-per-pass** verified cuts, atomic **zero residue** cleanup, a **fresh-context-window subagent diff & guard audit** (eliminating self-grading bias), and an explicit escape hatch when a check or rule blocks the cut.
- **Explicit verdicts:** `Delete`, `Replace with Native`, `Collapse`, `Converge`, `Keep`, and `Keep (Flagged)` (plus a mandatory **Kept (Load-Bearing)** report section that proves restraint).

## Pair with `grounded-agents`

- **[grounded-agents](https://github.com/Dankosik/grounded-agents)** is an always-on ~335-word `AGENTS.md` floor that prevents speculative architecture *while doing normal feature and bug-fix work* (and intentionally forbids unsolicited cleanup sweeps).
- **`deep-simplify`** is its explicit, user-invoked brownfield counterpart: you call it deliberately when you want to audit a diff, PR, module, or subsystem and safely remove accumulated accidental complexity.

`deep-simplify` is fully self-contained and works standalone without `grounded-agents`.

## Invocation & default modes

`deep-simplify` is **user-invoked by design** (`disable-model-invocation: true` in `SKILL.md` and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`). It adds zero tokens to routine coding turns on supporting harnesses (Claude Code, Codex, Antigravity) and never triggers unsolicited refactors.

It uses a **risk-tiered default** with progressive disclosure (`SURGICAL.md` is never loaded during read-only audits):

- **Read-only requests** (`audit`, `inspect`, `plan`, or no-edit intent): read-only audit; stops before any edits or builds.
- **Narrow target** (diff, PR, or focused slice with runnable tests and edit intent): sweeps, then loads `SURGICAL.md` to execute, verify, and report.
- **Broad target** (module, subsystem, whole repo, or unrunnable tests): audits first with a **Top Recommendation** and confirms the slice with the user before loading `SURGICAL.md`.
- **Clean safety boundaries:** uncertain external consumers or unexplained hazards stay **`Keep (Flagged)`** as Open Questions; known-safe cuts hitting **one-way doors** (shared manifests, public APIs, active fault paths, destructive migrations, untestable seams, or out-of-scope root causes) are reported as **Proposals** for user confirmation.

## Quick start

Install globally with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Dankosik/deep-simplify -g
```

Or clone directly into your local skills directory:

```bash
git clone https://github.com/Dankosik/deep-simplify ~/.agents/skills/deep-simplify
```

Invoke explicitly on a diff, PR, or subsystem:

```text
/deep-simplify audit src/billing
```

```text
/deep-simplify simplify the current uncommitted diff
```

```text
Use deep-simplify to inspect packages/webhooks for unnecessary layers, wrappers, and speculative mechanisms before we touch anything.
```

## What's inside

- [SKILL.md](SKILL.md) — Canonical vocabulary (including **one-way doors** and **locality**), steps-first workflow (scope/mode, top-down sweep with fresh-context-window discovery brief, 4-step Decision Gate with dependency-aware collapsing, Audit report & Top Recommendation), top-down layer table, and 6 Removal Hazards.
- [SURGICAL.md](SURGICAL.md) — Disclosed edit & verification protocol loaded only at Step 4 in Surgical mode: contract snapshot, baseline & tight red-capable characterization/differential tests, one-theme-per-pass atomic zero residue, equivalence proof with blocked-check escape hatch, fresh-context-window subagent diff & guard audit, and self-contained Surgical report.
- [agents/openai.yaml](agents/openai.yaml) — Codex/OpenAI agent descriptor pinning `allow_implicit_invocation: false`.

## Credits and inspiration

Built using the [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) craft. Draws on John Ousterhout's *A Philosophy of Software Design*, Rich Hickey's *Simple Made Easy*, Chesterton's Fence, Emil Kowalski's `remove-animations` subtraction archetype, Matt Pocock's `codebase-design`, `code-review`, `diagnosing-bugs`, `grilling`, `pr`, and `writing-for-agents`, and failure-mode analysis from OSS tools including `tt-a1i/simplify-codebase`, `Yevanchen/reclaim-code-entropy`, `agent-sh/deslop`, and `peteromallet/desloppify`.

## License

[MIT](LICENSE)
