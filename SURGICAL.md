# Surgical Execution & Verification

Loaded only in Surgical mode (after Steps 1–3 of [`SKILL.md`](SKILL.md), and user confirmation for broad targets). Shares `SKILL.md`'s vocabulary, Proposal boundaries, and Removal Hazards.

## 1. Baseline, contract snapshot & characterization-first

Complete before any production edit:

- State the external contract concisely for non-trivial **seams** (inputs, outputs, side effects, preserved public names).
- Run native build/typecheck and external-**seam** tests on unmodified code; record pre-existing failures separately.
- **Weak or mock-only coverage:** add a focused characterization or differential test at the external **seam** asserting observable outputs on real boundary inputs (no new mocks or tautologies), and confirm it passes before editing. If tests cannot run, downgrade to a Proposal.

*Done when:* baseline checks and added characterization tests run green on unmodified code.

## 2. One theme per pass & atomic zero residue

- Land one coherent **seam** or theme per verified pass; keep a cut only when checks stay green with fewer moving parts.
- Delete each cut's full **residue** atomically: orphaned types and wrappers, mock-only **seams** and test hooks, dead config/env keys (after clearing Wire and Dynamic Discovery hazards), empty files, stale comments.
- **Replace, don't layer:** delete white-box delegation and mock-choreography tests; re-target observable-contract assertions onto the surviving **seam**.
- On rollback, revert only your own hunks, leaving unrelated edits untouched.

*Done when:* each pass is verified before the next and leaves zero **residue**.

## 3. Equivalence proof & blocked-check escape hatch

- Run native build/typecheck, static checks, native validators (scripts, CI, infra), and external-**seam** tests. Every pre-existing behavioral assertion must pass unmodified through the surviving **seam** (no skipped tests, weakened assertions, or new mocks).
- If a check looks wrong, flaky, or unreachable, or a rule blocks the cut, stop and report the block or downgrade to a Proposal.
- Search the whole repo (source, tests, configs, CI, IaC, schemas, docs) for every removed symbol, env var, config key, metric, and error code.

*Done when:* all checks run green on the final state (observed output) and repo-wide search finds zero references to removed identifiers.

## 4. Independent diff & guard audit

After Step 3 passes, dispatch a **fresh-context** subagent to audit `git diff` and new untracked test files (`git ls-files --others --exclude-standard`) against surrounding files. Pass the diff, new test paths, relevant files, and **Removal Hazards** from [`SKILL.md`](SKILL.md) in full. Omit your edit rationale.

Subagent brief: *"Account for every removed branch, guard, condition, error mapping, and hazard surface. Each removal must be provably dead, superseded by a named surviving owner or native primitive, or user-approved. Check that new tests assert observable seam behavior rather than mocks or tautologies. Flag unexplained drops or weak tests with file:line evidence."*

Fix or restore flagged drops or weak tests and re-run Step 3. *(Without subagents, run this audit directly.)*

*Done when:* every removed guard, branch, mapping, and new test is accounted for.

## 5. Surgical report

Use the Audit report sections from [`SKILL.md`](SKILL.md) with mode `Applied`, omitting Top Recommendation, adding atomic **residue** removed under **Proposals & Residue**, and replacing Evidence & Unverified with **Verification & Unverified** (baseline and final checks run, repo-wide search, diff-audit verdict, and unverified gaps).
