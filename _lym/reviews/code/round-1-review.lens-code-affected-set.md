```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set, covering what the diff's changes force outside the lines it touches. I made one tool call (a grep), and I created no throwaway repositories.

**Per change, the set I found:**
- **`NotifyAsker` and `NotifyFrom` gain a `run` argument.** Covered.
  - Callers: burlercli, loomcli, webstercli, reedcli (`oomnotice.go:60`), adoptcli (`check.go:452`, `holdcheck.go:350`), and the test at `notifyhalt_integration_test.go:128-129`.
  - `notifierwiring_test.go:61` asserts the source still contains `orchcli.NotifyAsker(`, which stays true.
  - `NotifyFromScoped` still has non-test callers in `beamcli/dobbyintake.go:49` and `dobbyevents.go:21`, so it is not dead code.
  - The three untagged `NotifyRunFrom` sites (`beamcli/dobbydeps.go:596` and `:987`, `adoptcli/holdcheck.go:358`) now set `Run`.
- **`PostAsProgram` now reroutes by `tags.Run`.** Covered. Its non-orchcli callers, `loomcli/parentseatwiring.go:106` and `driftwiring.go:183`, already set `Run`.
- **New `autonomy-route` row.** Covered. `stopclass/actions.go`, `stopclass_test.go` and the table row in `docs/overview.md` all carry it. Those two files are the only ones holding the row's text, apart from `.lym/` and `_lym/`.
- **Question-stall chase-line format.** Covered. The refactor produces the same text as before, and `QuestionChaseID` has a test.
- **`LogEntry`, `Log` and `Forward` moved out of `fold.go` and `verbs.go`.** Covered. The `cmd/lym/filelength_test.go` ratchet is updated, and the `verbs.go` header no longer lists `forward`.
- **New `.lym/autonomy` directory.** Covered. `lymdirs.AutonomyDirName` is added, and `pattern/PATTERN-lym-files.md` lists `tick.json`, `relay.json` and `forwards`.
- **New creel verbs, `Fallback` and `Marked`.** Covered in `creelengine/doc.go`, `creelcli/doc.go`, `protocol.go`, the journal record, the carry records and the daemon dispatch.
- **Dobby seam docs.** Covered. `dobbyengine` seam comments and `beamcli/doc.go` are updated.
- **Declared PATTERN changes.** Unverified. The decision record's Constraints say `PATTERN-autonomy-table` "changes as listed below", but nothing is listed, and the diff touches only `PATTERN-lym-files`. I cannot see a declared-changes list in this context, so no finding.

**Findings:**

1. **MEDIUM, consistency.** `contracts/stencils/autonomy/autonomy-kind-question.md` (and `autonomy-kind-run-post.md`) conflict with the verdict frames they are filled into.
   - The question rules say "Answer it yourself ... and never relay it".
   - `autonomy-verdict-operator.md` says "Relay it to the operator ... take none of its steps yourself".
   - `autonomy-verdict-held.md` says "Nobody takes this item's step".
   - The verdict stencil is chosen independently of the kind stencil (`item.go` `instructionOf`). D4 says the instruction must never name a step the item's row does not give the orch.
   - I did not confirm which levels give the design-question row the `operator` or `held` verdict.
   - Fix: make the kind fragment verdict-aware, or gate the step sentences so they appear only in the `orch` frame.

2. **LOW, scope.** The `lym creel post` help text in `creelcli/cli.go` (about lines 354-380 of the diff) loses unrelated documentation.
   - Dropped: the "--wait-reply marks it too" clause, the line "The relay takes a post only from an orch whose slack button is on", and the `lym creel post --reply 12 "done"` example.
   - No decision licenses this, and my grep found no remaining reference.
   - Fix: restore the three lines, keeping only the new autonomy-module sentence.

**Tool call:** one `grep` over `internal` and `cmd` for the `Notify*` and `PostAsProgram` callers, the `triage_skip` row text, the removed help-text strings, and `post --parent` in specs and docs. My context had no caller listing outside the diff.
