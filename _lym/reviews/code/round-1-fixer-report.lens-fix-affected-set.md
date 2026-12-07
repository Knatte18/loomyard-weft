```yaml
lens: fix-affected-set
outcome: reported
```

Checked that the fix covers every member of each set-shaped finding (F7, F8, F9, F10, F12, F13). Four stale siblings, all `LOW`.

Findings left unchecked: none of the set-shaped ones. F1–F6 and F11 have single-site premises, so I reran no search for them.

1. **LOW**, F10 sibling: `internal/tenderengine/resume.go:265` still carries the old wording.
   It reads "spawnOwed spawns the pushes and the board sync that a pause held back and the lift uncovers". This is the claim F10 removed from `tendercli/cli.go` and `tenderengine/doc.go`, since a run pause holds back no pusher.

2. **LOW**, F12 sibling: the `skipsCheck` doc in `internal/loomcli/prepush.go` (about line 121) is unchanged.
   It reads "It needs none when pushes or git are off, the pair is the prime, or a pause covers the run." Only the `pauseCovers` parameter sentence below it was corrected. The pusher's check passes a `pauseCovers` that is always false, so the lead sentence should say "a pause the check yields to".

3. **LOW**, F6/F7 sibling: `internal/runpusher/doc.go:57` was not updated with `pushledger/ledger.go`.
   It reads "It also holds the last attempt's failure, and why no pusher pushes the target, which a pusher that serves it clears."
   - A check stop now stays until an attempt passes the check, so serving the target no longer clears it.
   - `LastFailure` now also holds the failure that ended a pusher, not only an attempt's.
   - Line 52, "It writes that reason, or the failure that ended it, into an owed target's entry", still holds.

4. **LOW**, F7 sibling: the summary describes `LastFailure` as always a failed push.
   `internal/dobbyengine/doc.go:631` says "the last push's failure", and `owedLine` prints "retried after its last push failed: <x>" and documents "the last push's failure". Since `recordFailure`, `<x>` can be a failed ledger, pause or ahead read where no push ran, for example "retried after its last push failed: read failed".

Tool calls (none of these searches or files were in my context):
- Grepped the repo for lift and "pause held back" wording, to find other F10 sites.
- Grepped the repo for pre-push pause wording, to find other F8 and F12 sites.
- Grepped for ledger reason and failure descriptions and read `runpusher/doc.go` lines 40–62, to find F6/F7 twins.
- Grepped `dobbyengine/doc.go` and the resume files for the summary's and F10's wording.

No throwaway repositories created.
