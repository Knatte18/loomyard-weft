```yaml
lens: way-forward
outcome: reported
```

Lens way-forward: the next step each new refusal, stop or recovery names, and whether it can succeed.

**MEDIUM: Card 3 (remove-rule), action list.** `Removal`'s actions run through `runRule`, which keeps only each outcome's `Class` and `Detail` string (`internal/fabricengine/executor.go:147-151`). The card does not say the engine returns the runner's own error after the list ends, so the wrapped sentinels can be lost:
- `RemoveLocal` gets `ErrPairBusy` from `commitRecordsPathsTry` (`remove.go:780`). `pairteardown/originseams.go:200` matches that sentinel to report Busy, and the way forward is then "wait for the holder … then re-run `lym cleanup --apply`" (`fabriccore/originended.go:96`). Rebuilt from `Detail`, the same failure reads as an entry `Error` with no way forward.
- A failed archive tag must still wrap `ErrArchiveFailed`. `battencli/wire.go:474` matches it to name "fix the failure … then resume this run with `lym batten run`".
- Card 2 makes the `ActionTag` runner `createTagAt`, which wraps nothing (`archive.go:364-378`). Card 3 only lists `tagWeftTipForArchive`, the function that does wrap, under Uses.
- The same applies to `ErrStrayPathKept` (`wire.go:471`).
- Fix: state that the verb returns the failed action's original error, or that the runner wraps it in today's sentinel. Name a `TestRemoval` or engine row that checks `errors.Is` for `ErrPairBusy` and `ErrArchiveFailed`.

**MEDIUM: Card 2 (teardown-child-rule), `TeardownResult` and the notice's way forward.** `TeardownResult` lists the tags, the weft delete fields and the task fields. It never says that a failed owed push, tag or tag push sets the archive error. `FailedTeardownSteps` (card 1) reads that error to name the "archive of its records" step and `recordsArchiveWayForward` (`remoteteardown.go:256-257`). It is also what `keepFailedTeardown` writes into the pending record. Without it, a job that stopped before any delete mails nothing, and `RunTeardownChild` clears the pending record (`remoteteardown.go:520-523`). The re-run that would push the tag is then never named.

**MEDIUM: Card 2, read failures.** The card says "A failed read is a transport read failure the rule decides on", but it never says what `TeardownChild` or `OwedTagPushes` answers on a `ReadFailure`. Today an unreachable origin in `pushLocalArchiveTags` or `remoteHeadTip` stops the job with an error wrapping `ErrArchiveFailed`, and the notice names the hand push and re-run (`archive.go:299-302`, `remoteteardown.go:118-119`). Two things depend on that:
- If the rule reads the failure as no tags and goes on, a delete on origin could follow, which breaks the push-before-delete promise.
- If it ends with no archive error, the way forward is lost as in the finding above.

No `TestTeardownChild` row covers the unreachable-origin read.

**LOW: Card 2, records-root lookup failure.** Today a `RecordsRepoRoot` failure after the archive is its own step: "the lookup of its records repository", whose way forward is `rerunWayForward` (`remoteteardown.go:132-136`, `254-255`). Card 1 keeps the fact in `TeardownOutcome`, but card 2 moves the root lookup into the reader and never says which outcome or read failure sets it. That notice branch then becomes unreachable, and no row covers it.

**LOW: Card 2, discard seam call.** The `SeamDiscardOrigin` runner is `discardTaskBranchOnOrigin`. Its `DiscardResult` (archive tags, `OriginDeleted`) and its error feed `discardWayForward` (`remoteteardown.go:252-253`). The card says nothing about how they get back into `TeardownOutcome` or `remoteOutcome.discard`. Without that, the discard's failure notice and hand-push way forward have no source.

**LOW: Card 4 (cleanup-rule), `CleanupOrphan`.** The rule is said to "skip a busy lock with `teardownLockHeldReason`, and another lock error fills `Error`". But `runRule`'s lock callback returns its error straight out of the run (`executor.go:118-121`), so the rule never sees a busy lock. The card does not say the engine turns the lock outcome into a fact, so the skip, its "re-run the cleanup once it finishes" reason (`cleanup.go:195-199`) and its busy row cannot be reached as written. Card 5's `RemoteWarpDelete` busy branch has the same gap.

Tool calls:
- Read `internal/battencli/wire.go:465-485`, `internal/pairteardown/originseams.go:192-206` and the `Parent` lines of `internal/pairteardown/handover.go`, to confirm which callers match `ErrArchiveFailed`, `ErrStrayPathKept` and `ErrPairBusy` and the remedies they give. My context had only the sentinel names and line numbers, not the remedies.
