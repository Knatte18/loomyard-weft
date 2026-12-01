# Webster accepts agent reports and lets a decision clear a failed batch

A batch that failed its done-check could not be cleared by a parent's `--drops-create` decision, so the only way forward was `lym webster reset --to batch-start`, which discards the batch's commits.
This change fixes that, and it makes the implementer report, `record-batch` and `recover-batch` accept more of what an agent writes.
It also keeps the implementer to the test baseline a card asks for.

Closes #321
Closes #318
Closes #320
Closes #340
Closes #343

## What changes

**A recorded drop clears a failed batch without a reset** (`internal/websterengine/recheckbatch.go`, `internal/webstercli/recoverbatch.go`).
- A batch that failed on its done-check findings alone now records the report the failure archived (`BatchState.DoneCheckReport`).
- The next `recover-batch` call re-runs the post-batch checks from that report at HEAD before it spends a recovery.
- When the checks pass, as once a decision drops the failing Create target, the batch is recorded done.
  The call exits 0 with the done digest and `"rechecked": true`.
  This holds even when the batch's recoveries are used up.
- When the checks fail again, the batch is re-failed on the new findings and the recovery spawn goes on as before.
  The refusal names those new reasons.
- The re-check runs only over a clean worktree.
  HEAD must be the commit the batch failed at, or sit above it by clean parent merges alone.
  Otherwise the re-check is skipped, and a warning on the refusal says why.
- The failure's way forward now offers the dropping decision beside the amendment and the plain recovery, and the exhausted-recovery refusal names the reasons the batch last failed on.

**`--drops-create` refuses a target no card spells** (`internal/loomcli/decision.go`, `internal/runplan/createtargets.go`).
- A target that is not a Create target as a card of the run's plan spells it is refused, with the closest Create target and its card named.
  Before, it was recorded and skipped no done-check, as with the missing `plan:` prefix in the reported run.
- A run with no plan, or a plan naming no Create target, is refused with a way forward.
  A plan that does not parse is refused pointing at `lym loom validate-plan`.

**A report with an unquoted colon is read as written** (`internal/runplan/report.go`).
- When a report does not decode, `ParseReport` decodes it again with each plain free-text value holding `: ` quoted.
  The fields are `need`, `journal`, a rename's or signature change's `reason`, a signature change's `declared` and `built`, and a read's `holds`.
  It takes that second decode when it succeeds and otherwise returns the first decode's error.
  Block scalars are left alone.
- A `NEEDS_PARENT` question with a colon now reaches the parent.
- The weaver stencil tells the agent to double-quote `need`, `reason`, `declared`, `built` and `holds`.
  The implementer stencil names `need`, `reason`, `declared`, `built` and the `unrelated` lines.

**The report can express a changed signature** (`signature_changes`).
- Each entry gives `target`, `declared`, `built` and `reason`, and `target` and `built` are required.
- The list rides the digest and the Master's progress lines, and `begin-batch` shows it to the next batch as `signature changes`.
  It also carries the earlier batches' changes as `earlier signature changes`, so a later batch builds against what was built.
- A recovery's or re-begun fork's digest lists the batch's earlier attempts' changes too, and `reset --to batch-start` clears them with the commits that built them.
- The weaver journal lists each change as a `signature change:` line.
- The list is informational like `renames` and changes no verdict.

**The implementer takes a baseline from the old code** (`webster-body-implementer.md`, `weaver-template-batch.md`).
- A card that asks for expected values captured from a run of the old code has the capture run before the first edit of the code that produces them.
- The values are never taken from the new code, and reading the old code does not stand in for the run.
- When the capture can no longer run as the card asks, the implementer stops and reports `NEEDS_PARENT`, naming the capture and the commit it needs.

**The fork-count warning names its transcripts** (`internal/websterengine/audit.go`).
It lists each counted transcript and says it does not change the batch's verdict.

## Design decisions

- The re-check reads the archived report instead of re-Distilling a live one, since the report's originating HEAD may have moved.
  This is the one place a report is distilled again after terminal classification.
- A re-check that fails again keeps the first failure's archived report name, so a later re-check still finds it.
- A re-check that errors without failing the batch persists the plan-fingerprint re-baseline the post-batch pass already earned.
- `ParseReport` quotes rather than refuses because a refusal spent one of the batch's recoveries on a quoting slip.
  The stencils also ask for quoted fields, so well-formed reports never need the fallback.

## To check by hand

Nothing here was run against a live Webster run; the unit tests cover the paths below.
- Run `recover-batch` on a batch failed by `create-not-done` after recording `--drops-create` with the card's spelling.
  Expect the batch recorded done with `"rechecked": true` and no recovery spent.
- Confirm in `internal/websterengine/recheckbatch.go` that a dirty worktree is skipped with a warning and never passes the re-check.
- Confirm that a failed attempt's signature changes reach a later batch's digest, in `internal/websterengine/beginbatch.go`.
- Confirm that the Merge danger blast radius below covers the loom decision verb, the shared `runplan` report parser and the weaver engine.

## Known gaps

- Signature changes reach the next batch's line and the earlier-changes tail, but no review stage reads them (`internal/websterengine/runlevel.go`).
- The weaver journal lists signature changes, but nothing in `internal/weaverengine` reads them back.
- A batch that stops on `NEEDS_PARENT` over a baseline it cannot capture has no clear path to a resume in `internal/websterengine`.
- The `recover-batch` re-check outcomes are only partly asserted in `internal/webstercli/verbs_test.go`.
- The last-failure clause of the exhausted-recovery refusal is not asserted in `internal/websterengine/recoverbatch_test.go`.
- A re-check that errors without failing the batch persists the plan-fingerprint re-baseline in `internal/webstercli/recoverbatch.go`.
  A failure of that persist is reported beside the error; its test coverage is thin.

## Merge danger

**Door:** two-way
**Blast radius:** runplan
