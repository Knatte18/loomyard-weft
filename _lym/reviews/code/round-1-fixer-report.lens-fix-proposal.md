```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out. Four findings.

1. **MEDIUM — `internal/fabriccli/requiredseams_integration_test.go`, the F11 `self` status block: the new assertion passes with `Reserved` broken in a full package run.**
   - It relies on `ErrReplayerMissing`, and its comment says "this binary registers no reader of".
   - That is false. `removelanding_integration_test.go:57` calls `boardkit.InstallReplay(t)`, which registers once per process and is never restored (`internal/testkit/boardkit`: "The registration is never restored").
   - `TestCommand_RemoveRefusesWhileALandingStands` is serial, and its file sorts before `requiredseams_`, so it runs first.
   - With `Reserved` returning false, the reconcile then reads the ledger. `self` is not on the board, so it is not ended and `err` is nil. Report entries come from pairs, so nothing else shows it.
   - The parent's mutation check used `-run` filtered to this test, so it never saw this.
   - A trigger that does not depend on the replayer is needed, for example a `self` status that does not decode: `runRecorded` errors only if `self` is not reserved.

2. **MEDIUM — `internal/fabricengine/doc.go`, `# Required seams` (F12 as proposed): the narrowed sentence is still false.**
   - It now says the push, origin reads and reconcile reach run records, locks and status records "only through seams".
   - Push: `retryWeftPush` calls `takeoverStop` or `primePushTakeovers`. These go through `ReadUpstreamTakeover` (`takeover.go:95`) to `originStatusAtTip`, which decodes with `shedengine.ParseStatusTolerant`.
   - Reconcile: `readOriginEnded` calls `withoutFinalizeEntered`, in `replay.go`. That file takes paths from `shedrun` directly (`:277`, `:305`, `:388`).
   - Origin reads: `OriginBattenStatus` and `OriginParentRunStatus` decode through shed.

3. **LOW — `internal/fabriccore/action.go:16` against `pushside.go` (F1 as proposed).**
   - The doc still says "ActionRefDelete deletes a ref: Store, Origin, Ref and Expect".
   - The push rule now emits a `ref_delete` with no `Ref`, and neither the kind's doc nor the rule says that this delete is the tracking ref of the pushed branch.

4. **LOW — `internal/pairteardown/runread.go`, `childOnOrigin` error (F9 as proposed): the printed path is wrong in an anchored hub.**
   - `shedrun.TreeRunFileRels(slug)` has no anchor prefix. The read path is `path.Join(anchor, statusRel)` (`originreads.go`, `originStatusBytesAtTip`).
   - So the error names a path that does not exist at the tip.
   - The new comment "built this same path" is also false when the anchor is not `.`.

I found no breakage in the other proposals I challenged. F5's cuts beyond the review's candidates are the parent's own changes and I did not audit them.

Tool calls:
- `boardkit.InstallReplay` and `fabriccli` registrations: the registration's lifetime was not in context.
- `shed*` uses on the push and reconcile paths, and the `action.go` ref docs: those files were not in context.
- The top of the `removelanding` test and a replayer grep: I needed to know whether that test is serial.
