```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F10's search (production comments claiming test uses) across the whole engine, and check the F9 and F11 sets.

`grep` over the non-test engine files found comments of the same kind that the fix left alone. I read the hits in `merge.go` and `hubworkspace.go`.

**LOW — `internal/fabricengine/hubworkspace.go:30-31`, untouched by the fix.**
- The comment on `hubWorkspaceBeforeLockHook` reads "A test that sets it must not be parallel."
- No file in `internal` or `cmd` references the variable except its own file. A grep for `hubWorkspaceBeforeLockHook` and `HubWorkspaceBeforeLock` found nothing else.
- It is the same defect as F10: a seam justified by a test use no test makes.
- It sits outside the five sites the review named.

**No finding — `internal/fabricengine/merge.go:27`.** `lockWaitHook` is a "test seam", and `export_test.go:116` stores to it. A test still sets it, so the claim holds.

**No finding — `internal/fabricengine/add.go:31`.** "Tests set these fields directly" is true. `SkipPush` is set in tests in `configcli`, `fabriccli` and elsewhere.

**F9 and F11: no findings.**
- F9: the `fabricengine` tests have no `RegisterBoltReplayer`, `emptyRunLedger` or `PushFailureGone`, so the stand-in is fully gone.
- F9: `_lym/landing/summary.md` and `docs/overview.md` have no stale "gone" class mention.
- F9: the new auth row matches the review's class list. The red-check showed it fails when the auth mapping is removed.
- F11: no other fabricengine test registers a fake replayer.

I did not run the F10 search for the other phrasings the grep could miss, such as "so a test" or "for tests" in comments that wrap onto a second line. It matched on one line at a time.

Tool calls (3):
1. `grep` over the non-test engine files for test-use phrasings in comments. My context held only the five named sites, not the whole set.
2. `grep` for the stand-in names across the engine tests, summary, `docs/overview.md` and `doc.go`. My context could not show leftovers outside the files already read.
3. A `sed` plus `grep` over `merge.go`, `hubworkspace.go` and the tests, to see whether a test sets each hook the comments name.
4. A second `grep` for who references `hubWorkspaceBeforeLockHook` and `lockWaitHook`, to confirm no test sets the first and one does set the second.

No throwaway repositories created.
