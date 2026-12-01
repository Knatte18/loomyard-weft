```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Fix bullets of the board entry's Goal.

**Decisions** (the record has no `## Decisions` headings and no `Added after Discussion` entries, so the four Fix bullets of the Goal are the decisions):
- F1: a `DoneWrite` for a run whose board entry is gone succeeds.
- F2: one landing's failed `DoneWrite` no longer stops `settleParent` from pushing the parent's tip.
- F3: a Finalize that lands a tip origin already holds, for a run already marked done, records no new landing.
- F4: an owed retry that fails the same way repeatedly is logged with its cause.

**Per change → decision**
- C1 `boardengine/store.go`: the `ErrTaskNotFound` sentinel, `SetStatus` wrapping it, and the `SetStatus` doc line. Forced by C2. `DoneWrite` can only tell a missing entry from other errors through `errors.Is` on a sentinel. The message text stays the same, so the `"task not found: nonexistent"` assertions in `store_test.go` still hold.
- C2 `runpusher/parentseams.go` `DoneWrite`: a not-found error counts as done; the `ParentDeps.DoneWrite` doc changes with it. → F1.
- C3 `boardengine/board.go:247`: one doc line on `SetStatusPushed` naming `ErrTaskNotFound`. Forced by C1/C2, since it documents the error that `DoneWrite` now reads through this path. No other line of `board.go` changes. → forced (F1).
- C4 `parent.go`: `settleOnOrigin` and `settleLandings` return `unsettled` apart from hard errors, `settleParent` returns `owed(unsettled)` only after the push and the second settle, and `SettleRefused` passes it on the same way. → F2.
- C5 `parent.go` `pushParent`: skips a landing whose tip origin holds, and `removedFromParent` is folded into the loop. Forced by C4: an unsettled landing whose tip origin holds stays in the ledger and would otherwise be pushed by SHA and refused as non-fast-forward (`parent.go:563`). → forced (F2).
- C6 `parent.go` `dropLandedElsewhere`: skips a landing whose tip origin holds (commit edb86668). Forced by C4. Before this change, an unsettled landing whose tip origin holds never reached `dropLandedElsewhere`, because `settleLandings` returned before it ran. Now it does, and it could be dropped before its done write settles (`parent.go:325`). → forced (F2).
- C7 `parent.go`: the pending error is wrapped as `"mark run %s done: %w"`. Supports F4, so the logged cause names the run. → F4.
- C8 `parent.go` `RecordLanding` and `parentseams.go` `landingSettled`: record nothing when the run's entry is done or gone and origin holds the tip; a failed read fails open. → F3. The check sits in the shared writer, not the Finalize seam alone, so it also covers:
  - the queue move-mark writes (`fabriccli/anchordeps.go:638`), which are Finalize landings of a batch;
  - `prepareParent` (`parent.go:213`), where it cannot fire, because `LandingCommits` lists only commits past origin.

  Counting "gone" as done is licensed by F1's premise. Not unrequested scope.
- C9 `run.go`: the `owedStreak` type and `owedRepeatsLogged` constant, the `note` call in `pushUntilLevel`, and the `Run` doc. → F4.
- C10 `runpusher/doc.go`: four lines describing C2, C4, C8 and C9. → forced (doc of traced changes).
- C11 `loomcli/parentpush_integration_test.go`: the `prune` helper and four subtests. → F1, F2, F3 (both the done and the pruned rows).
- C12 `runpusher/run_test.go`: `TestRun_LogsAnOwedCauseThatRepeats`. → F4.
- C13 `loomcli/finalize_queue_integration_test.go:1131`: `q.addRun("other", "", false)`. Forced by C8. Without a board entry for "other", the standing landing at `q.primeHead()` would count as settled and be skipped, which breaks the fixture's premise. → forced (F3).

**Per decision → changes**
- F1: C1, C2, C3, C11.
- F2: C4, C5, C6, C11.
- F3: C8, C11, C13.
- F4: C7, C9, C12.

**Findings:** none. Every change traces to a Fix bullet or is forced by one that does, and every Fix bullet is built.

Tool calls: none. I made no throwaway repositories.
