## Goal

````markdown
Imported from [issue #509](https://github.com/Knatte18/loomyard/issues/509).

## What happened

A fixer for code review round 1 of a tenter bump reported this friction note:

```
F1's proposed fix put the stand-in login file under lym's temp root, which tenter refuses because the policy grants that root.
The `fix` named the login-file rule as unverified only for reads by a nested start, not for where the file may lie,
so finding this took a read of tenter's protected-file check.
```

## Why it is abnormal

A review finding's proposed fix carried a placement that tenter's policy refuses.
The finding flagged only one part of the login-file rule as unverified, so the fixer learned the placement was refused only by reading tenter's protected-file check.
Nothing the review or fixer has on hand states where a login file may lie under the tenter policy.

## What to do

- Make the review stage state the login-file placement rule as a fact it checks, so a proposed fix does not put the file under a root the policy grants.
- Or surface the protected-file rule to review and fix agents, for example in the tenter section of their stencils.

Provenance: tenter-bump-v0-12-0/burler-code-r1.md
````

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): No test seam: the fix is stencil prose only

Decision: Land the added bullet in contracts/stencils/burler/burler-review-format.md (67b0384b6) without a red-first test.

Rationale: The change adds reviewer guidance prose to a stencil; the login-file rule itself is already enforced in internal/tenting emptyLoginFile, and a test asserting a stencil's static wording would pin text, not behaviour.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
