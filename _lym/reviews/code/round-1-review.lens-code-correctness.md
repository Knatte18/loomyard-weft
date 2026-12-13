```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, running each new or changed function and branch against concrete cases.

**List (function or branch: case run, result)**

`internal/fabriccore`
- `PlanBoltSquash`: empty chain, only in-window commits, first run, trailered prefix then missed days, every commit old so `Rest` is empty. Correct.
- `SquashedChain` and `boltSquashMessage`: `Kept` 0 and >0, baseline and day group. Correct.
- `CheckSquashedChain`: empty, wrong length, wrong tip, group tree or rest field. Correct for what it compares.
- `checkBaselineDay`: a `Last` dated before its predecessor is refused; a later commit ageing past the cutoff clears the hold. Correct.
- `boltSquashFlow`:
  - Skip switches, a failed or deferred owed push, a skipped or failed first pull and unequal tips are correct.
  - Nothing to fold, a failed import, a failed rebuild read and a lease rejection are correct.
  - A push that fails in transit reads as `refused`, as card 2 asks, so it is not a finding.
  - Closing pull failure: F2.
- `boltSquashPullError`, `outcomeError`, `outcomesOfKind`: nil `Pulled`, skip with and without detail, failed class. Correct.

`internal/fabricengine`
- `Bolt.Squash`: skip held, `runRule` error, squashed, non-squashed. Correct. Concurrent local commit: F1.
- `readBoltSquashTips`: each of the three calls failing. Correct.
- `importedBoltSquashTip` and `runBoltSquashImport`: `Kept` 0 and >0, import error. Correct.
- `runBoltSquashPush`: HeadRef or namespace error, lease rejection, success. A push that landed but reported an error is healed by the next attempt's pull. Correct.
- `runBoltSquashOwedPush`, `outcomeClassOf` lease case: correct.
- `realignBolt` and `expireRealignedReflogs`: success, conflict, dirty, absent ref, symbolic `origin/HEAD`, the closing pull after the tracking ref moved. Correct.

`internal/gitrepo`
- `FirstParentChain`: nine fields, short record, bad date. Correct.
- `ImportChain` and `importStream`: empty input, bad SHA, root and from-parent streams, leftover scratch ref, fast-import failure. Correct.
- `ExpireUnreachableReflog`: named ref and HEAD. Correct.

Wiring
- `boltSquashDue`: zero state, done day, new day, 30 and 61 minutes. Correct.
- `squashBoard`: nil seam, in flight, switch or owner or pause errors, state write failure before start. Correct.
- `finishBoltSquash`: empty outcome, changed and repeated outcome, a start before midnight that ends after it, state write failure (F3). Day comment: F4.
- `boltSquashWhat`, `loop` re-exec gate, `tick`: correct.
- `hubBoltSquash`: config error, losses, verb error. Correct.
- Config key and event kind: correct.

**Findings**

- **F1. LOW, design.** `internal/fabriccore/boltsquashday.go:579-592` (with `internal/fabriccore/boltrealign.go:129-138`).
  - **Summary:** if the read tip itself folds, a board commit made before the closing pull is not replayed from that tip onto the new one.
  - **Case:** no board commit for 8 days, so `Rest` is empty. A write lands between the tip read and the closing pull.
  - **Result:** `Head != LastHeld` and there is no twin, so the verdict is `RealignKeep`. The ordinary replay then counts from the merge base (the kept prefix) and would carry the old commits back onto origin. With `Kept == 0` there is no merge base at all.
  - **Why it matters:** this contradicts D5's "the squash lands first and D6 replays that commit onto the new tip".
  - **Limits:** the window is narrow. I read this from the code and did not run it.
- **F2. LOW, design.** `internal/fabriccore/boltsquash.go:239`.
  - **Summary:** a failed or skipped closing pull is returned as the bare pull error or skip detail.
  - **Gap:** nothing says the squash already landed or that the next pull realigns the board. Card 5 step 7 asks the error to name that.
- **F3. LOW, design.** `internal/dobbyengine/boltsquash.go:113-119` and `:173-184`.
  - **Summary:** `squashBoard` clears `d.boltSquash` before `finishBoltSquash`.
  - **Case:** if `UpdateState` then fails after a pushed squash, the outcome is dropped.
  - **Result:** no event and no dobby log line are written. D8 calls that event the one durable trace of the rewrite. The day also stays open.
- **F4. NIT, consistency.** `internal/dobbyengine/boltsquash.go:72`.
  - **Summary:** the comment says `OutcomeDay` is the UTC day the attempt "ended on".
  - **Actual:** `finishBoltSquash` stores the day it started (`:171`, `:179`). The `:164` doc comment ("that one ended on another day") repeats the wording.

Tool calls: none. No throwaway repository was created.
