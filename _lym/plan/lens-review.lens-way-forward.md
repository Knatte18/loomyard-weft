```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. For each refusal, stop or recovery step the cards add, I checked whether the next step it names can succeed from the state it leaves.

**Findings**

1. **MEDIUM — D3/D5/D4 (cards 5 and 7): a failed rebuild check or a non-lease refusal is retried hourly with no way forward.**
   - Card 5 step 3 ends a `CheckSquashedChain` mismatch as `BoltSquashFailed`. Step 4 ends any non-lease push error, such as a protected branch, as `BoltSquashRefused` with git's message.
   - Card 7's `boltSquashDue` retries both hourly. A mismatch rebuilds the same chain from the same inputs, since the card says `ImportChain` gives the same SHAs for the same input, so it fails the same way every hour until origin moves. A protected branch keeps refusing.
   - The only trace is one event line per outcome per day. `recordEvent` is the plain `hubevents.Draft` with no class or delivery (`internal/dobbyengine/events.go` `daemon.recordEvent`), so nothing reaches the orch, and the line names no next step.
   - Proposed fix: card 5 words a way forward into the `Failed`/`Refused` error, such as "turn `fabric.bolt_squash` off from the prime worktree and report the mismatch", or "lift the branch protection on origin's board ref". Card 7's what carries the error text, so it then names the step.

2. **MEDIUM — D5 step 1 (card 5): the replay losses of the step-1 push are dropped.**
   - Card 5 calls `b.Push(SyncOptions{})` and defines `Losses` as "the `[]ReplayLoss` its pulls' replays lost or refused, taken from its mutation record".
   - `Bolt.Push` builds its own `Mutations` and returns its losses (`internal/fabricengine/bolt.go:129-138`). They never reach the verb's record, and card 8's `boardengine.AppendReplayLosses` never sees them.
   - A local board change that the push's retry replay lost to origin's value goes unrecorded. The existing `pullBolt` path records such losses.
   - Proposed fix: call `b.PushRecorded(opts, rec)` on the verb's own `rec` (`bolt.go:149`), or append `Push`'s returned losses to `Losses`.

3. **LOW — D3 (card 3): a failed `ImportChain` leaves its scratch ref behind.**
   - Card 3 deletes `importScratchRef` with `update-ref -d` only after the stream's `done`.
   - A fast-import that fails midway, or an error on reading the marks, leaves `refs/gitrepo-import/scratch` standing. It keeps the partial rebuild reachable, past housekeeping's prune, until the next successful import overwrites and deletes it.
   - Card 5's expiry assertion and card 3's "leaves no ref" subtest test only the success path.
   - Proposed fix: card 3 deletes the scratch ref on every return path, failure included.

**Each recovery step**
- Card 5 step 1, push error or pull skip → `Failed`, hourly retry: progresses once the cause clears. A diverged Bolt's skip detail names the operator's way forward, but it reaches only the event record.
- Card 5 step 2, tips differ → `Failed`, "a later attempt pulls again": progresses.
- Card 5 step 3, check mismatch → `Failed`, hourly retry: does not progress (finding 1).
- Card 5 step 4, lease refused → retry rebuilds from origin's new tip after step 1's pull: progresses.
- Card 5 step 4, other refusal → `Refused`, hourly retry: does not progress (finding 1).
- Card 5 step 5, pull error or skip after the push → "the next pull realigns the board": progresses.
  - The tracking ref sits at the new tip, through `UpdateRemoteBranchLeased`'s `recordLandedPush`, and its reflog keeps the read tip, so the realign verdict finds the last-held tip.
  - A board push meanwhile goes through `retryBoltPush` → `realignOrReplayBoltOntoUpstream`, which realigns.
- Card 4, expiry failure → Warn, the realign stands: progresses.
- Card 7, switch off, owned elsewhere or hub paused → no start recorded, re-checked each tick: progresses.
- Card 7, a read error → step error under `stepFailed`, retried each tick: progresses.
- Card 8, a config load error → the step error from `Enabled`, whose message names `lym fabric reconcile`: progresses.

I made no further tool calls.
