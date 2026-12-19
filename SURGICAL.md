# Surgical Execution & Verification

## 1. Baseline, contract snapshot & characterization-first

- State the external contract concisely for non-trivial **seams** (inputs, outputs, side effects, preserved public names).
- Run native build/typecheck and external-**seam** tests on unmodified code; record pre-existing failures separately.
- **Weak or mock-only coverage:** add a **tight**, **red-capable** characterization or differential test at the external **seam** asserting exact observable outputs from an independent expected value (known-good literal or recorded real output) on real boundary inputs, and confirm it passes before editing. If tests cannot run on this slice, downgrade it to a **Proposal**.

*Done when:* baseline checks and added **red-capable** seam tests run green on unmodified code (observed output). No green baseline, no production edits.

## 2. One theme per pass & atomic zero residue

- Land one coherent **seam** or theme per verified pass; keep a cut only when checks stay green with fewer moving parts.
- Delete each cut's full **residue** atomically: orphaned types and wrappers, mock-only **seams** and test hooks, dead config or env keys (after clearing Wire and Dynamic Discovery hazards), empty files, and stale comments.
- **Replace, don't layer:** delete white-box delegation and mock-choreography tests; re-target observable-contract assertions onto the surviving **seam**.
- On rollback, revert only your own hunks, leaving unrelated edits untouched.

*Done when:* each pass is verified before the next and leaves zero **residue**.

## 3. Equivalence proof & blocked-check escape hatch

- Run native build/typecheck, static checks, native validators (scripts, CI, infra), and external-**seam** tests. Every pre-existing behavioral assertion must pass unmodified at full assertion strength through the surviving **seam**.
- If a check looks wrong, flaky, or unreachable, or a rule blocks the cut, stop and report the block or downgrade to a **Proposal**.
- Search the whole repo (source, tests, configs, CI, IaC, schemas, docs) for every removed symbol, env var, config key, metric, and error code.

*Done when:* all checks run green on the final state (observed output) and repo-wide search finds zero references to removed identifiers.

## 4. Independent diff & guard audit

After Step 3 passes, dispatch a review subagent **started with a fresh context window**. Pass only the inspection commands (`git diff`, `git ls-files --others --exclude-standard`), affected file paths, and **Removal Hazards** from [`SKILL.md`](SKILL.md) pasted in full (the subagent has no other access to it). Withhold your edit rationale so the audit stays independent.

> Account for every removed branch, guard, condition, error mapping, and hazard surface. Each removal must be provably dead, superseded by a named surviving owner or native primitive, or user-approved. Verify that new tests assert observable **seam** behavior from independent expected values rather than implementation details or tautologies. Flag unexplained drops or weak tests with `file:line` evidence.

Fix or restore flagged drops or weak tests and re-run Step 3. *(Without subagents, run this audit directly.)*

*Done when:* every removed guard, branch, mapping, and new test is accounted for.

## 5. Surgical report

- **Verdict & Scope:** `Applied`, scope, and verdict.
- **Simplifications:** ordered top-down (`file:line`, verdict, **invariants** preserved, hazards cleared; add a tiny before/after call-tree or file-tree sketch for multi-file `Collapse`/`Converge`).
- **Kept (Load-Bearing):** preserved mechanisms with the **invariant**, **Chesterton's Fence**, or policy independence that saved each, plus `Keep (Flagged)` items.
- **Proposals & Residue:** cuts hitting **one-way doors**, plus atomic **residue** removed.
- **Verification & Unverified:** baseline and final checks run, repo-wide identifier search, diff-audit verdict, and remaining unverified gaps.
