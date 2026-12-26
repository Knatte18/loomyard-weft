```yaml
lens: code-correctness
outcome: reported
```

My task: the code-correctness lens, run over every function and branch the diff changes. I read the code and ran no tests.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `pauserecord.WokeWithin` | nil sleeps; grace 0; end exactly `grace` ago | correct (false in each) |
| `WokeWithin` | sleep end later than `now`, after the clock is set back | wrong, finding 3 |
| `summarisePushes` threshold | one 52-minute sleep, threshold 10m | correct, posts 10m after the wake |
| `summarisePushes` | first tick after a wake | correct, `tick` stores the sleep before `pushSummary` reads the record |
| `summarisePushes` | nothing owed after a posted summary | correct, the all-clear branch returns before the threshold |
| `summarisePushes` | `Threshold` or `ReadState` fails | correct, returned and retried |
| `summarisePushes` | sleeps closer together than the threshold | wrong, finding 1 |
| `gateUntilJudged` | first call passes, `end` is set, or a run joined | correct, no notice |
| `gateUntilJudged` | the pause is cancelled or the lock is lost | correct, returns its ending untold |
| `gateUntilJudged` | nil `WokeRecently`; `Notify` fails | correct, told once; a failed send is logged and not retried, as before |
| `gateUntilJudged` | recent wake on two reads, then none | correct, one late notice carrying the latest result |
| `gateUntilJudged` | the sleep falls inside the pause | can notify too early, finding 2 |
| `orchNotice` | no orch strand; post fails | correct, unchanged behaviour |
| `wokeRecently` | prime, geometry or state read fails | correct, logged and false |
| `wokeRecently` | state file absent or undecodable | correct, no sleeps, so false |
| `wokeRecently` | fabric config does not load | false, but the log misreports it, finding 5 |
| `endWait` | no wait; wait with a held notice; read fails | correct |
| `batchHeldNotice` | sender is no program; not a held notice; read fails | correct |
| `batchHeldNotice` | answerer working | correct, batched and never mailed |
| `batchHeldNotice` | wait at exactly one hour | correct, mailed and wait dropped |
| `batchHeldNotice` | wait update fails | correct, returned before the event is recorded |
| `batchHeldNotice` | hand-on begun but its dispatch failed | wrong, finding 4 |
| `handOnQuestion` | entry with `Orch`; no orch recorded; dispatch fails | correct, the entry stays for a retry |
| `relayAnswer`, `startHandOn` | reply refused | correct, question handed on |

**Findings**

1. **LOW, design**, `internal/dobbyengine/pushsummary.go:154`. Repeated sleeps can hold the summary back without limit.
   - Any recorded sleep that ended within the threshold blocks the post, and a gap over one minute counts as a sleep (`internal/pauserecord/sleep.go:13`).
   - With a 30-minute threshold and a machine that sleeps after every 25 awake minutes, a push owed all day is never reported. That includes a refused push, which this summary lists.
   - Under `AwakeSince` it would be reported after 30 awake minutes in total.

2. **LOW, design**, `internal/landingshed/finalize_outage.go:53-54`. The read after the pause can still miss the wake.
   - The pause uses a timer. If the machine sleeps 1m55s into a 2-minute pause and that timer stops during sleep, the pause ends about 5 seconds after the wake.
   - The dobby records the sleep only at its next tick, after its own remaining wait. `loop` also runs `pullBolt` before `tick` (`internal/dobbyengine/loop.go`, `handover.go:23-33`), so the record can come later still.
   - `WokeRecently` then reads false and the notice goes out seconds after the wake. I did not confirm `sleepContext`'s clock.

3. **LOW, design**, `internal/pauserecord/sleep.go:69`. A sleep that ends in the future counts as a recent wake.
   - If the wall clock jumps 3 hours ahead, that is recorded as a sleep ending at the wrong time. Once the clock is corrected, `now.Sub(sleep.End)` is negative and below any grace.
   - Both notices are then held for about 3 hours plus the grace.
   - Fix: also require that `sleep.End` is not after `now`.

4. **LOW, design**, `internal/relayengine/wait.go:99`, with `answeredQuestionOf` at `wait.go:119-126`. The orch can still get both mails when a hand-on is retried.
   - Tick N: `startHandOn` stores `HandOn`, then `dispatch` fails.
   - Tick N+1: the mailbox is read before the answerers are settled (`mailbox.go`, `Tick`). A held-turn notice finds no working answerer, because `HandOn` is set, and is mailed. The question follows in the same tick.
   - This contradicts the new text in `internal/relayengine/doc.go`: "It never goes to the orch, also when the question does".
   - The skip on `HandOn` predates the diff.

5. **NIT, consistency**, `internal/loomcli/landingnotice.go:47`. The warning names the wrong consequence when fabric config does not load.
   - `pushTimingOf` returns a zero timing, so the grace is 0 and no wake counts as recent.
   - The log says "loom pusher: fabric config not loaded, pushing on the default timing" (`internal/loomcli/pusher.go:377`). It says nothing of the dropped grace, unlike the function's other three failure branches.

**Tool calls**
- Call 1: `pullBolt`, `probeOwner`, `ReadState`, `nextWait` and the dobby's `sleep`. My context lacked what runs before the sleep is recorded, and how an absent state file reads.
- Call 2: `catchUp` and the wiring of `Gather.Sleep` and `PullBolt`. My context lacked their bodies and which functions are wired in.

I created no throwaway repository.
