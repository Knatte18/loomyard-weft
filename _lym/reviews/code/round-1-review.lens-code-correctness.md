```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff. I traced the code by reading it and ran no tests.

**List: function or branch, the case I ran, result**

dobbyengine, chase path:
- `chaseStall` first chase, sent, at `full` and at `halts`: correct.
- `chaseStall` first chase taken by a piecer, then handed on: `ChasedAt` moves to the hand-on and nothing goes while the piecer is in flight. Correct.
- `chaseStall` with the first chase counted and `Chases`=0 from an old record: reads as 1, and the next chase is numbered 2. Correct.
- `chaseStall` on a chased overrun stall kept by the at-work branch (empty `detail`): **wrong, F1**.
- `chaseStall` on a chased stall that a lym-set or hub pause held, after the lift: **wrong, F3**.
- `postDue` at counts 1, 2 and 3, with a post that failed: correct.
- `postDue` at count 2 after a wait of hours: **questionable, F6**.
- `postStall` with Slack failing, and with `Reach` failing or the button off: retried, and the line is owed to the orch. Correct.
- `chaseAgain` with `ErrNoOrchStrand` at `full` (counted) and at `halts` (retried): correct.
- `chaseAgain` with another send error that persists: **F7**.
- `chaseCount`, `lastChase`, `sameStall` with zero times: correct.
- `coverStall` when the covering stall has a wait on it: **F8**.

dobbyengine, lines:
- `chaseLine` and `stopWhat`, child and batten stop, each kind: correct. The overrun kind with no detail is F1.
- `decisionTail`, `postWay` and `knockOffHaltLine` on a halt: correct.
- `stallPostLine` for a question on a batten stop, and for the idle and pause kinds: **F9, F10**.

dobbyengine, pause stall and run notices:
- `readPauseStall` with `Quiet`=0, one tick short of the window, a new pause entry, and a hold added over the entry: correct.
- `readPauseStall` with a recorded stall that carries `HeldAt`: **wrong, F2**.
- `runNotices` and `runNotice` for a failed batten run with: no child, a halted child, a dead driver, a quiet child: correct.
- `nudgeTakesIdle` for a halted batten run: correct.

Chase wait:
- `RecordChaseWait` with an absent file, a missing run, an unchased key, a replaced wait and expired waits: correct. A concurrent `saveKnockOffs` keeps the waits.
- `chaseWaitStands` at the boundary `Until == now`: the wait has ended. Correct.
- `parseChaseWaitUntil` with `90m`, `0`, a negative duration, a past time and junk text: correct.
- `dobbyWorktreesAbove` with the prime as parent, a nested beam, a cycle and a read error: correct.
- `recordChaseWait` when `DobbyGeometry` fails: **F11**. With a gate stall key: **F5**.

Pause record:
- `CoverageOf` with no entry, a lym entry alone, a lym entry plus a hub pause, and a hold over a lym entry: correct.
- `Pause` for a new lym entry: correct. A chosen plain pause over a live lym entry: **wrong, F4**.
- `PausePair` and both `prepush` call sites, with a pause error and an already paused run: correct.
- `pushCheckPauseReason` with a long reason: **F12**.

**Findings**

**F1. BLOCKING, design. `internal/dobbyengine/runstall.go:194-199`, reached from `knockoff.go:672`.**
- Summary: a chased row-overrun stall is now chased again every interval, and posted at `full`, while the run is at work.
- The `atWorkRuns` branch keeps the chased stall but does not add its kind to `unread`, so `knockOffRun` (`knockoff.go:411-419`) calls `chaseStall` on it.
- Before the diff, a chased slow stall did nothing further there. Now `chaseAgain` sends a line each interval, and `postStall` posts a knock-off.
- The kept stall has no `detail`, so the line reads `running at Darn-Write ; way forward: …`, with the time and bound missing (`chaseline.go:84`).
- This is the normal outcome of a good chase: the orch nudges the agent, the agent resumes the same row, and the chases go on.
- Fix: keep the stall while the run is at work, but neither chase nor post it. Add a row for it.

**F2. MEDIUM, design. `internal/dobbyengine/pausestall.go:27-29`.**
- Summary: a lym pause stall that another pause once held is never chased again.
- Case: a lym pause stands, then a hub-wide pause or a hibernate covers the hub for one probe tick. `LymReason` reads empty, so `holdKnockOffs` (`knockoff.go:454-458`) stamps `HeldAt` on the recorded pause stall.
- After the hub pause lifts, the lym pause still covers the run. `readPauseStall` returns `recorded[i]` with `HeldAt` set and never calls `liftStall`, so `chaseStall` returns at `knockoff.go:628`.
- That brings back the endless silence of cause 2, even for a stall not yet chased.
- Fix: clear the hold when the lym pause alone covers the run again, and count the interval from then.

**F3. MEDIUM, design. `internal/dobbyengine/knockoff.go:471-476` (`liftStall`).**
- Summary: a chased stall stays silent for good after any pause, including one nobody chose.
- Case: a question or halt is chased, then a push-check pause or a hub pause covers the run and is lifted while the stall still stands. It keeps `HeldAt`, so it gets no further chase and no post.
- The stated reason is that the pause answers the chase. That does not fit a lym-set pause or a hub-wide one.
- The Goal says a stall that still stands is chased again after each further interval.

**F4. MEDIUM, design. `internal/tenderengine/pause.go:170-177`.**
- Summary: a plain pause the operator or orch sets over a live lym entry is still chased as if nobody chose it.
- Case: the push check pauses a run, then the operator runs `lym tender pause <slug>`. The entry is returned unchanged with its `LymReason`, and only a `HoldReason` is written onto it.
- `CoverageOf` (`record.go:263-270`) therefore still reports a lym reason.
- Fix: clear `LymReason` when a request that carries none lands on the entry.

**F5. MEDIUM, design. `internal/beamcli/chasewait.go:30-50`, `contracts/orchrole/role-chases.md:23-24`.**
- Summary: the documented command breaks for a gate stall, because its key contains `|`.
- The key is `gate-<pid>|<nanos>` (`runstall.go:327`, `gatehold.go:217-219`). Typed as the prompt says, the shell pipes at the `|`, so the verb runs without `--until` and no wait is recorded.
- Fix: quote the key in the help, the prompt and the example, or give the key a shell-safe separator.

**F6. LOW, design. `internal/dobbyengine/knockoff.go:664-667`, `696-699`.**
- Summary: when a wait set after the second chase ends, the knock-off post goes on that same tick.
- `sinceLast` counts the waited time, so at count 2 the post goes out ahead of chase 3 and the orch gets no interval to act.
- `role-chases.md:25` tells the orch only that the stall "is chased again if it still stands".

**F7. LOW, design. `internal/dobbyengine/knockoff.go:723-733`.**
- Summary: at `full`, a persistent orch send error other than `ErrNoOrchStrand` after the first chase now blocks the Slack post.
- The count stays at 1, so `postDue` never holds. Before the diff the post followed the first chase whatever happened to later sends.

**F8. LOW, design. `internal/dobbyengine/knockoff.go:416`, `433-436`.**
- Summary: a wait on one stall also silences the other stalls at its place.
- Case: the orch sets a three-hour wait on a verify stall, and an agent asks a question at the same row. The waited stall still covers the question, so it is not chased until the wait ends.
- The verb's help says it quiets only the named stall.

**F9. LOW, design. `internal/dobbyengine/chaseline.go:178-179`, `postWay`.**
- Summary: the post of an open question on a halted batten run asks for the wrong thing.
- `readQuestionStalls` also runs for a batten stop. The post then says the question is unanswered but closes with "reply here with how to settle the batten run".
- Fix: choose the closing text by stall kind as well as by stop.

**F10. LOW, consistency. `internal/dobbyengine/chaseline.go:170-178`.**
- Summary: the idle and pause posts pair a start time with a duration counted from another moment.
- The idle post reads "every agent idle since 10:00 for 33 minutes", where the 33 minutes count from when the stall opened, after the quiet window. `runstall_test.go` pins a case with about 79 idle minutes.

**F11. LOW, design. `internal/beamcli/chasewait.go:77-80`.**
- Summary: every `DobbyGeometry` error is skipped silently, so an unreadable anchor, even the prime's, is reported as "no dobby on this machine has chased a stall".
- Fix: skip only an absent worktree, and report any other error.

**F12. LOW, design. `internal/dobbyengine/pausestall.go:30-31`.**
- Summary: the reason is cut at 200 characters, which can drop the step the line tells the orch to take.
- The text opens with a fixed prefix and then the moved branches with their states. The way forward comes last (`prepush.go:463`), while the chase says "mend what the pause's reason names".

**Tool calls**
1. `state.UpdateJSON` and `lock`: how a state update treats a missing directory or file, which `RecordChaseWait` can meet. Not in context.
2. The uses of `runStatePaused` and the batten pause hold: whether a tender pause turns the batten state to `paused`, which would bypass the pause stall. It does not. Not in context.
3. `stopReason`, `HaltKey` and `gateHoldKey`: the reason's layout and the key formats behind F5 and F12. Not in context.

I created no throwaway repository.
