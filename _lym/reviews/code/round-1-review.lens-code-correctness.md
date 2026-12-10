```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with concrete inputs.

**List: each function or branch, the case I ran, and the result**

- **`runpusher.pushUntilLevel`, check at the start of a pass** (`run.go:392`). Case: `Replaced` returns true on the second sighting. It returns stopped with an empty decline and no error. `Run` releases the lock, and `noteDeclined` with no reason and no error writes nothing. **Correct.**
- **`runpusher.awaitMark` after `Wait`** (`run.go:507-512`). Case: replaced after a wait. It returns `errBinaryReplaced`, and `pushUntilLevel` (`run.go:410-413`) maps it through `errors.Is` to a stop with no reason. Case: `Wait` returns ctx's error. That error is returned before the binary read. **Correct.**
- **`runpusher.awaitDue` after `Wait`** (`run.go:553-558`). This is the only other `deps.Wait` call; a grep found exactly two. Same mapping, at `run.go:418-421`. **Correct.**
- **Callers of `awaitDue`, `awaitMark` and `Run`.** `pushUntilLevel` is the only caller of the two waits, so `errBinaryReplaced` never leaks into `recordFailure`. `Run` runs only in `lym loom pusher` (`loomcli/pusher.go:124`). The dobby's `settleRefusedParent` (`dobbydeps.go:327`) builds `NewDeps` but never calls `Run`, so it costs only one stat. **Correct.**
- **`binaryReplaced` with a nil `Replaced`.** Returns nil. **Correct.**
- **Two sightings needed before `Replaced` reports true** (`selfexec.go:104`, `changedTwice`). Case: a records target with no milestone. `nextDue` makes the wait run up to `fabric.push_max_age_min`. The first wait end after the deploy is only the first sighting, so the pusher keeps its lock through a second whole wait. That wait can end early on a wake or a milestone. **Works, but slower than the docs say** (finding 2).
- **Restart after the exit.** The prime dobby's tick calls `restartHubPushers`, which restarts the board, prime and landing targets (`dobbydeps.go:380-394`, `637`). So an entry whose `LastFailure` stands is retried within a tick, and `owedLine`'s `retried=true` holds for those targets. **Correct.**
- **`owedLine`, board key with no attempt, no `Declined` and no `LastFailure`.** `PushStep` takes the `RepoBolt` branch, which ignores the nil dirs (`failedpush.go:68-71`). The branch is checked before the general no-attempt case. A records branch keeps the plain line. **Correct.**
- **`seedStencilsAt`.** No writes: returns before the commit. Write skipped: returns at `res.Skipped`. `!res.Committed`: no start. Committed: one start with the Bolt directory. A failed start is logged and the command does not fail. **Correct.**
- **`describedBeamOf`.** Prime dobby: `describesOwn` is false; with `driven` empty it returns `("", false)` without calling `RunParent`, so there is no nil dereference. With `driven=["r"]` and parent `r` it returns `("r", true)`. Parent `""` returns false. An unreadable parent is logged and returns false. For a beam dobby whose parent is its own slug, the own branch is taken. In `countLandings`, `beam == d.geom.Slug` never matches a driven slug for the prime, whose slug is `""`. **Correct.**
- **`countLandings` when `drivenDescribed` returns `ok=false`.** **Wrong** (finding 1).
- **`describeTargets`.** A `ReadState` error is returned before the own target runs; the old path failed on the same read, so the outcome is the same. Empty `DrivenDescribes`: only the own target. `DrivenBeams` unreadable: the driven targets are skipped and their records kept. A slug no longer driven: its record is dropped. A seam error: logged per beam and the record kept. **Correct.**
- **`describeTarget.update` and `setDrivenDescribe`.** A missing record gives a zero value; the mutation runs, and the record is deleted when empty or set otherwise. In `concludeDescribe`, `update` with a missing record mutates nothing and the delete is a no-op. `endDescribe` removes the record once its landings and agent are gone. **Correct.**
- **`describeStep` with every target returning nil.** `errors.Join` returns nil. **Correct.**
- **`spawnDescribe`, `settleDescribe`, `draftFindings` and `stopDescribeStrand` on a driven target.** They use `t.seams`, `t.draftDir` and `t.slug` throughout, with no leftover `d.deps.BeamDescribe` or `d.geom.Slug`. **Correct.**
- **`dropDrivenDescribe` with an agent in flight.** The record is dropped and the strand is not stopped; the docs say it ends at its timeout. **Correct as documented.**
- **`drivenDescriber` with the beam's worktree gone.** `NamedWorktree` errors, and the seam failure is logged with the record kept. `drivenBeams` also filters out a beam whose pair is gone, so the record is dropped on the next tick. Config, drafts directory and pull request read all use the beam's worktree, the same as `beamDescribeDeps` for a self-driven beam. **Correct.**

**Findings**

1. **LOW, design.** Location: `internal/dobbyengine/tidy.go`, `countLandings` (`driven, _ = d.drivenDescribed()`).
   When the driven-beam list cannot be read during the landing count, every fresh landing into a root-driven beam is marked in `CountedLandings` and goes to the tidy alone. That landing is never described.
   The episode logged in `drivenDescribed` (`describe.go`, about line 218) says the landings wait ("the root-driven beams this dobby drives are unreadable; their descriptions wait"), so the log contradicts what happens.
   The impact is limited: the next member landing rewrites the whole description from the beam's commits.
   Fix: return an error from the count so the landings stay uncounted, or log that they are dropped.
   Evidence: diff `tidy.go` hunk at lines 216-235, and `describe.go`'s `drivenDescribed`.

2. **LOW, consistency.** Location: `internal/runpusher/run.go` doc of `Run`, `internal/runpusher/doc.go`, and `pattern/PATTERN-pair-remote.md` (the added bullet).
   All three say the pusher exits at its next pass or at the end of a wait once the binary is replaced. `selfexec.Watcher.Replaced` reports true only when two consecutive reads see the change.
   The first read after a deploy always returns false. A records target with no milestone then waits up to `fabric.push_max_age_min` more and keeps its lock for that time.
   Evidence: `internal/selfexec/selfexec.go:102-111` and `changedTwice`; `run.go` `nextDue`, the max-age branch.

**Tool calls**
- grep for the callers of `awaitDue`, `awaitMark`, `binaryReplaced`, `runpusher.Run` and `NewDeps`, and the seed's skip path: needed to confirm `errBinaryReplaced` cannot leak to another caller and that `Run` runs only in the pusher process.
- Read `dobbydeps.go:318-340` and `loomcli/pusher.go:100-140`: to check whether a long-lived dobby process runs `Run` in-process.
- Read `run.go:496-600` and grepped every `deps.Wait` site: to check that every wait is followed by the binary check, and to see `nextDue`'s wait lengths.

No throwaway repository was created.
