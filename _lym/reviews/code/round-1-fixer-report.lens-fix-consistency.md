```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set.

Findings:

1. **LOW**: `internal/loomcli/doc.go`, the paragraph on the pre-push reconcile (twin of F12).
   It still says "The reconcile is skipped when pushes are off, in the prime, under a pause and at Finalize", right after "The pair's pusher passes the pre-push origin reconcile before each push".
   F12 corrected the same claim on `prePushCheck.skip` and `skipsCheck` to exempt the pusher's check from the pause skip, but this sentence was left as it was.
   The "Running" paragraph earlier in the same file says the pusher runs it "under a pause of the run too".

2. **LOW**: `internal/runpusher/doc.go:56-57` (F6 and F7).
   It says "It also holds the last attempt's failure, and why no pusher pushes the target, which a pusher that serves it clears."
   A serving pusher now keeps a check stop until an attempt passes the check (`markOwed`, `clearCheckStop`).
   `LastFailure` can now also be the failure that ended the pusher, such as a failed read.
   The `pushledger.Entry` comments were updated for both; this twin was not.

3. **LOW**: `internal/tenderengine/resume.go:265` (twin of F10).
   The `spawnOwed` comment still reads "spawns the pushes and the board sync that a pause held back and the lift uncovers".
   F10 reworded the same claim in `tendercli/cli.go` and `tenderengine/doc.go`.

4. **LOW**: `internal/dobbyengine/pushsummary.go`, `owedLine` (F7).
   `noteDeclined` now puts any failure that ended the pusher into `LastFailure`, including a failed ahead, pause or ledger read.
   `owedLine` prints it as "retried after its last push failed: …", though no push failed in that case.

Tool calls:
- One grep and `sed` read of `internal/runpusher/doc.go`, `internal/loomcli/doc.go` and twin phrases across `internal`, `pattern` and `docs`; my context held only grep hits of those doc files.

No throwaway repository created.
