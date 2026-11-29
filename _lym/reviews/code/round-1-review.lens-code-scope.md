```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the board entry, and report each goal point that no change builds.

**Decisions.** These are the goal points of `## Goal` → `## Idea`. The record holds no `Added after Discussion` entries.
- G0 (lead line): pushing is asynchronous and batched, so no verb waits on a push, whether directly or through a lock that a pusher or puller holds.
- G1: never hold `board.lock` or the weft write lock across a push-lock wait or a fetch. Fetch without the write lock, then take it only for the local replay and commit.
- G2: `decision add` returns in about a second, once the record is committed locally and the live agents are told.
- G3: measure each step of the verb under load, before and after the change.

**Per change:**
- C1, Bolt pull reorder (`bolt.go`: `fetchForPull`, `pullLocked`, `pullFetched`, `Pull`, `PullThenCommitWritten`, and the `PushRecorded` doc): traces to G1.
- C2, `retryBoltPush` (fetch first, then the push lock, then try the write lock, then release it before `PushRebaseFree`) and the extracted `replayBoltOntoUpstream` (`pushclassified.go`): traces to G1 for the fetch, and to G0/G1 for holding the write lock across the push.
- C3, `lockWeftForReplay` takes the push lock before the write lock (`pull.go:458-487`), plus the `Fabric.Pull` doc line: traces to G1.
- C4, `retryWeftPush` releases the write lock before `PushRebaseFree`, plus the extracted `replayWeftOntoUpstream` (`pushclassified.go:1017-1101`): traces to G0, since the write lock was held across a push.
- C5, the package doc rule (`doc.go:169-172`): forced by C1 to C4.
- C6, the row "a held push lock delays the drop and the write, with the fetch done and the board write lock free" (`boltpullfirst_integration_test.go:608-662`): forced by C1.
- C7, commit a61395a76 rewraps comments: forced by C1 to C4.

**Per decision:**
- G0: C2, C4.
- G1: C1, C2, C3. Whether lock holders outside `internal/fabricengine` are complete is for the affected-set lens and the handler.
- G2: none. No change touches the `decision add` path.
- G3: none.

**Findings**

1. MEDIUM, scope. Location: `internal/loomcli/decision.go`, the `decision add` flow, which the diff does not touch.
   G2 is not built or shown.
   - The entry asks for `decision add` to return in about a second once the record is committed and the agents are told.
   - The diff changes no part of the verb.
   - The change description says it makes no claim about how long the verb takes after the change, so nothing in the range bears G2 out.
   - The entry names `notifyLiveRuns` as backing off from 1 s when the creel daemon must start. That backoff stays on the verb's path after `copyRecordToBoard`, and can by itself push the verb past "about a second".
   - Evidence: `_lym/discussion/decision-record.md:17,25`; `internal/loomcli/decision.go:1212-1218`; `_lym/landing/summary.md`, the "No timings were taken" and "Two smaller costs" bullets.
   - Fix: show the verb returns in about a second once the lock waits are gone, by timing it with a held push lock. Otherwise bound the creel-start backoff on this path, or have the parent record that the backoff is out of scope.

2. MEDIUM, scope. Location: the review range as a whole, which holds no measurement.
   G3 is not delivered.
   - The entry asks for each step of the verb to be measured under load, before and after.
   - No commit, test or description in the range carries any figure.
   - The description gives the reason as "the load that showed the delay cannot be reproduced on demand". That does not hold for the cause the entry names: a queue behind the push lock can be reproduced at will by holding the board and weft push locks while the verb runs, which the new test row already does for a pull.
   - Neither the record nor the commit messages carry a parent correction or `Pattern-Departure:` trailer that drops G3.
   - Evidence: `_lym/discussion/decision-record.md:26`; `_lym/landing/summary.md`, the "No timings were taken" bullet; the `git log` of `25108256e..HEAD`.
   - Fix: time each step of `decision add` (board copy, record commit, notify) with the push locks held by another process, before and after the change, and put the figures in the change description. Otherwise the parent rules G3 out and it is filed as a board note.

No unrequested-scope finding: every change traces to G0 or G1, or is forced by one that does.

Tool calls: none.
