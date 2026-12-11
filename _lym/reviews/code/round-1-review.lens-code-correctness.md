```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Per function and branch: the case I ran, and whether it is correct**

- **`dispatch`, the drop added before the hold** (`internal/autonomyengine/module.go`, around line 140): a stamped escalation whose child is running. It is dropped, nothing is mailed, and it returns nil, so the mailbox treats the message as delivered. Correct.
- **`settledStop`, `RunState` nil:** returns false and the item goes out. Correct.
- **`settledStop`, `item.Slug` empty:** for example a mailbox post without a run tag, or a line from `handDobbyLine`. Returns false. Correct.
- **`settledStop`, a `KindRunWatch` line that says halted, child `awaiting`:** this is in the standing set, so the line goes out. Correct.
- **`settledStop`, a `KindRunWatch` line that says halted, child `running`:** dropped. Correct.
- **`settledStop`, a `KindRunWatch` line that says running:** `RunWatchHalt` is false, so it falls to default and goes out. Correct.
- **`settledStop`, a `KindRunNotice` escalation whose child now awaits at a later Bouncer round:** the item still goes out (finding 1).
- **`settledStop`, a `KindRunWatch` line "halted … child awaiting at Code-Bouncer", child now `blocked` at another row:** the line goes out. That old halt line now describes a stop the run has left (part of finding 1).
- **`settledStop`, `RunState` returns an error:** for example `pairLocation` fails on a torn-down pair. It logs a Warn and the item goes out. The behaviour matches its comment. Correct.
- **`settledStop`, `found` false:** dropped, as its comment says. Correct.
- **`settledStop`, a `KindNotice` from `relay.go:302` or the `KindRunPost` held-turn notice from `wait.go:194`:** neither carries a halt stamp, so neither is judged. Correct.
- **`escalationStamped`:** a stamp with `class: review-escalation` and a non-empty settle and halt returns true. A line with no `; class:` returns false. Correct.
- **`RunWatchHalt`:** on `"[run watch] p: halted; batten running at Run-Shed; child awaiting at Code-Bouncer; since …"` it returns true. The input comes from `handRunWatchLine` (`dobbyautonomy.go:234`), and the module gets the raw line before `StampAutonomy` is applied, so the prefix holds. A line without the prefix returns false. A slug is kebab-case and never contains `": "`. Correct.
- **`pairRunState`:** reads the pair's `SelfRunID` status, which is the child. That is the same record that `arbiterHoldsChildStop` (`dobbyrunwatch.go:61`) and runfsm's Halted rule (`runfsm/state.go:93-104`) judge. `pairLocation` fails → error. File missing → `("", false, nil)`. Correct.
- **`answerSettledAccept`, decision continue:** returns false and the caller refuses. Correct.
- **`answerSettledAccept`, history [Code-Bouncer(accept, round 3), PR-Review], running:** answers settled for Code-Bouncer round 3. Correct.
- **`answerSettledAccept`, history [Plan-Bouncer(accepted escalation), Code-Bouncer(round 3 escalated, settled by continue, round 4 clean)], running:** Code-Bouncer's latest round has no escalation record, so `found` is false and the loop goes on. It reaches Plan-Bouncer and answers ok "settled" for the wrong row and round (finding 2).
- **`answerSettledAccept`, run `blocked` at a non-Finalize row after an earlier accepted escalation:** answers ok "settled" in place of the not-awaiting refusal (finding 3).
- **`answerSettledAccept`, `bouncerSubdir` error on a history producer:** returns false, so the caller refuses as before. Correct.
- **`answerSettledAccept`, `escalationFacts` error:** returns false and the caller refuses. The error text is lost, but the refusal is the same one as before the change. Correct by its own contract.
- **`answerSettledAccept`, the dropped return value of `output.Ok`:** `Ok` always returns 0 (`internal/output/output.go:17-21`). Correct.

**Findings**

1. **MEDIUM, design.** `internal/autonomyengine/settled.go:40-55` (`settledStop`).
   - The escalation check compares only the child's current state with `awaiting`; the halt-line check compares only state membership.
   - An escalation for a round already settled still goes out when the run has since reached awaiting at a later round or another Bouncer row. A halt line whose stop the run has left goes out the same way.
   - The stamp carries `halt: &lt;key&gt;`, built as "distinct for every stop" (`sheddriver/stopidentity.go:298`, `shedengine/status.go:155-157`). The status history's newest entry carries the same `HaltFacts.Halt`. A comparison is possible, but `RunState` exposes only the state.
   - The stale forward can lead the orch to settle the current round from an older round's notice.
   - Evidence: `settled.go:42-55`, `held.go:97`, `shedengine/status.go:155-157`.

2. **MEDIUM, design.** `internal/loomcli/circling.go`, `answerSettledAccept` (the `!found` → `continue` branch).
   - When the newest Bouncer row's latest round has no escalation record, the loop passes over that row to older Bouncer rows. This happens when a round settled by continue is followed by a clean round, since `ReadEscalationFacts` reads only the latest round (`shedadapters/escalationfacts.go:70-78`).
   - It then answers ok `settled` naming an older row's accepted round.
   - The late accept was aimed at a round settled by continue, which this change's own contract says keeps the refusal.
   - Evidence: `circling.go` lines 369-380 of the new file, `escalationfacts.go:66-78`.

3. **LOW, design.** `internal/loomcli/circling.go:203-207`.
   - The state != awaiting branch hands every `blocked` or `failed` run that is not at Finalize to `answerSettledAccept`.
   - A run blocked at an unrelated row after any earlier accepted escalation gets ok "settled … needs nothing" in place of the not-awaiting refusal and its way forward.
   - The note names the state and row, but the envelope is ok, which can hide a stop that needs the orch.
   - Evidence: `circling.go` diff hunk at line 203, plus the note text in `answerSettledAccept`.

**Tool calls**

- grep of `KindRunWatch`, `KindRunNotice` and `KindRunPost` across `internal`: to find where the module's items are built, which the manifest did not hold.
- read of `handRunLine`, `handDobbyLine`, `handRunWatchLine` and `runAutonomyStamps.stamp` in beamcli: to confirm the item's slug and whether its line is raw or stamped, which the manifest lacked.
- read of `output.Ok`: to check what its dropped return value means, which the manifest lacked.

I created no throwaway repositories.
