# Surgical Execution & Verification

Read this file only when entering Surgical mode (after completing Steps 1–3 of [`SKILL.md`](SKILL.md), and after user confirmation for broad targets). Uses the vocabulary and Removal Hazards defined in `SKILL.md`.

## 1. Baseline, contract snapshot & characterization-first

Complete before making any production edit:

- For non-trivial seams, state the current external contract in 2–4 lines (inputs, outputs, side effects, preserved public names).
- Run native build/typecheck and external-seam tests on unmodified code; record pre-existing failures separately from regressions.
- **Weak or mock-only coverage:** Before cutting an untested or mock-only seam, add a focused external-seam characterization or differential test (capturing pre-edit outputs across boundary inputs to compare post-edit) and confirm it runs green on unmodified code. If tests cannot run, downgrade that candidate to a Proposal.

*Done when:* baseline checks and every added characterization or differential test pass on unmodified code.

## 2. One theme per pass & atomic zero residue

- Apply one coherent seam or theme per verified pass rather than entangling unrelated layers in a single unverified batch. Keep a cut only when behavior and checks stay equal or stronger with fewer moving parts (**simpler wins**).
- Delete each cut's full footprint atomically: orphaned types, DTOs, aliases, re-exports, mock-only interfaces, mocks, test hooks, dead config or env keys (once Wire and Dynamic Discovery hazards are cleared), empty files, and stale comments.
- **Replace, don't layer:** delete white-box delegation and mock-choreography tests; preserve or re-target observable-contract assertions onto the surviving seam.
- On rollback, revert only your own hunks so unrelated workspace edits remain untouched.

*Done when:* each pass is verified before starting the next, and every cut leaves zero orphaned symbols or dead tests behind.

## 3. Equivalence proof & blocked-check escape hatch

- Run native build/typecheck, static checks, native validators (for scripts, CI, and infra), and external-seam tests. Keep every existing behavioral assertion passing intact through the surviving seam (no skipped tests, weakened assertions, or new mocks to force green).
- If a check appears wrong, flaky, or unreachable — or a rule blocks the cut — stop and report the block or downgrade the item to a Proposal rather than working around it.
- Search the entire repository (source, tests, configs, CI, IaC, API schemas, docs) for every removed symbol, env var, config key, metric, and error code.

*Done when:* all checks pass on the final state and whole-repo search returns zero lingering references to any removed identifier.

## 4. Independent diff & guard audit

After the final pass passes Step 3, dispatch a subagent with a **fresh context window** to audit `git diff` against the surrounding files. Pass `git diff`, relevant file paths, and the Removal Hazards section from [`SKILL.md`](SKILL.md) in full — omit your rationale for the edits so the reviewer evaluates independently.

Subagent brief: *"Account for every removed branch, guard, condition, error mapping, and hazard surface in this diff. Each removal must be provably dead, superseded by a named surviving owner or native primitive, or explicitly approved by the user. Flag every unexplained or unsafe drop with file and line evidence."*

Fix or restore any unexplained drop and re-run Step 3. *(If the harness does not support subagents, perform this exact audit directly against `git diff`.)*

*Done when:* every removed branch, guard, condition, and error mapping in the final diff is accounted for. Return to Step 4 of [`SKILL.md`](SKILL.md) to report.
