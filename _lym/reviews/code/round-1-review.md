---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: docs/overview.md:323
    summary: "The sweep missed a stale autonomy level name: the `internal/dobbyengine/` row still says a dobby `at full` hands its triage lines to the autonomy module, but cbcec9270 renamed the level `full` to `on`."
    fix: "In `docs/overview.md`, in the `internal/dobbyengine/` row of the package tree, replace `or at full hands each line, and its intake and tidy lines, to the autonomy module` with `or with auto on hands each line, and its intake and tidy lines, to the autonomy module`. Change nothing else in the row."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: contracts/specs/loom-plan-spec.md:359
    summary: "The new `unless no source edit can fix it` reads as the only exception, but a verify that fails on budget findings alone also gets no fixer, and a source edit could fix that one."
    fix: "In `contracts/specs/loom-plan-spec.md`, in the `Per plan` bullet, replace the line `unless no source edit can fix it.` with `unless no source edit can fix it or only budget findings stand.` Keep the line before it. `verifyOnce` in `internal/weaverengine/verify.go` sends a `BudgetOnly` result to `haltOnBudget`, which starts no fixer."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: docs/overview.md:409
    summary: "The row says a `lym config` write of an autonomy cell starts the hub config walk, but an editor save is such a write and reconciles nothing; only `--set` and `--unset` do."
    fix: "In `docs/overview.md`, in the `internal/hubreconcile/` row of the package tree, replace `or `lym config` write of an autonomy cell that needs it` with `or `lym config` `--set` or `--unset` of an autonomy cell that needs it`. Change nothing else in the row."
---

# Code review, round 1

The four corrections describe code that changed in `c2fcc0054..e779db993`, and each is right in its main point.
One stale claim in scope was missed, and two of the new wordings are not exact.

### [MEDIUM] The package tree still names the old autonomy level `full`

**Location:** `docs/overview.md:323`

**Issue:** The `internal/dobbyengine/` row says every dobby sends its orch triage lines, "or at full hands each line, and its intake and tidy lines, to the autonomy module".
Commit cbcec9270, inside the range the goal names, renamed the levels `halts` and `full` to `off` and `on`.
The same file says at line 2912 that `beam.autonomy` has two levels, `off` and `on`,
and at line 2934 that a stored `full` only still reads as `on`.
The goal asks for exactly such claims to be corrected.
A search of the in-scope markdown for the old names found no other stale use.

### [LOW] The verify fixer's exception leaves out a budget-only failure

**Location:** `contracts/specs/loom-plan-spec.md:359`

**Issue:** The changed sentence names one exception to the verify fixer.
In `internal/weaverengine/verify.go`, `verifyOnce` also starts no fixer when only budget findings stand, on the first run or the rerun:
`haltOnBudget` merges the parent once when the branch lacks baselines, and otherwise halts the row.
The code can be edited to mend such a failure, so "no source edit can fix it" does not cover it.
`docs/overview.md:1115` describes the case.

### [LOW] An editor save does not start the hub config walk

**Location:** `docs/overview.md:409`

**Issue:** The row now lists a "`lym config` write of an autonomy cell that needs it".
The doc of `internal/configcli` says that an editor save reconciles nothing, so that it can repair a file a reconcile cannot read,
and `refuseUncarriedOffCells` refuses such a save where the cell would not count.
Only `--set` and `--unset` reach `hubgeom.ReconcileCellNames`, as the matching text in `docs/shared-libs/configengine.md` says.

## Focus verdicts

- **The four corrected texts.**
  `docs/hub-view.md` matches `readRecords` in content and order, and `docs/shared-libs/configengine.md` matches `ReconcileCellNames`.
  The other two are F2 and F3.
- **The same facts elsewhere.**
  `docs/overview.md:1113` agrees with the code on the verify fixer.
  No other in-scope text found lists the hub view's records.
- **Groundwork, tackler, Land pull and landing batch.**
  The profile, dossier, pull and batch gate texts in `docs/overview.md` and `contracts/specs/board-entry-types-spec.md` match the code changes.
  No in-scope text found describes the tackler's log paths.
- **Gate and test behaviour.**
  `docs/dotnet-hub.md`, `docs/gate-farm.md` and the weaver section of `docs/overview.md` match the changes as their commits describe them.
- **Remaining changes.**
  F1 is the one stale text found.
  The `auto` button, gaming mode, manual farm start, local network, `lym stencil changed` and note placement texts match,
  and no in-scope text found points at raw data deleted in the range.
- **Rule against code.**
  No in-scope text found is one that a `PATTERN.md` rule or a spec sides with against the code, so no note was due.

These verdicts rest on reading the texts, the commit messages and the code named here.
No test was run, since the diff changes only prose.

## Rejected

- `docs/shared-libs/configengine.md:172` leaves out the motif config that `docs/overview.md:409` names (lens:code-affected-set):
  the omission predates the diff, and the one commit that changed `internal/hubreconcile` in the range is the level rename,
  so the goal's limit to claims about changed code leaves it out.
