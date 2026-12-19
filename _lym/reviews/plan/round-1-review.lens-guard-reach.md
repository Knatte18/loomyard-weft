```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach lens. For each guard, refusal or branch a card adds, I traced whether a real entry point can reach it.

**Per guard, reachable or not**
- Card 2 `decideGateBoundary`, pending step: reachable. `evaluateGate` sets `gatePending` when an entry returns pending (`wait.go:1946`).
- Card 2 `decideGateBoundary`, finalize: reachable on each of its three arms. These are no failing entry (`failedAt` stays -1 after a pass), a terminal failure, and a spent budget. A non-`PassOnCap` entry at `fails &gt;= Attempts` runs its closure again and can fail, because `evaluateGate` never changes a count (`wait.go:1888-1893`, `wait.go:1925-1940`).
- Card 2 `decideGateBoundary`, count and attempts read only when the index is 0 or more: reachable and needed. `failedAt` is -1 after a pass or a pending result (`wait.go:1854`, `wait.go:1945`). Pending and a failing index cannot hold together, since a pending or failed entry marks every later entry not reached (`wait.go:1862`).
- Card 2 `heldRepromptCount`: reachable on both arms. The count goes up when a `SessionBusyError` has `NoInputBox` set and resets on `ErrSubmissionNotLanded`, `ErrPaused` or a busy error with a box. It reaches `maxNoInputBoxReprompts` (`wait.go:688-699`).
- Card 2 `gateEntrySpecProblem`: reachable. It is the pre-loop check of an entry that sets `Final` but is neither `PassOnCap` nor `MayHold` (`wait.go:1845-1849`).
- Card 2 `gateEntryStateBefore` (Off, NotReached, LetThrough, closure runs): all four reachable (`wait.go:1858-1866`).
- Card 2 `gateResultState`, its four contract problems and three states: all reachable, in the same order as `wait.go:1888-1914`.
- Card 2 `gateRecheckDueAt`, true for a zero `last`: reachable before the first evaluation (`wait.go:563-565`).
- Card 3 `chooseTurnEnd`, gated count and gated keep-waiting: reachable (`wait.go:1279-1285`).
- Card 3 `chooseTurnEnd`, ungated count: reachable (`wait.go:1294-1296`).
- Card 3 `chooseTurnEnd`, ungated hold: reachable (`wait.go:1286-1292`).
- Card 3 `chooseTurnEnd`, ungated with "no waiting turn end recorded", file missing and shells past the bound, which keeps waiting: **not reachable** (finding 1).
- Card 4 `limitAsksSwitch`: every arm reachable. These are no switcher, a switcher with no reader where the caller needs one (`switchAtLoadLimit`), a covered run (`switchAccountAtLimit` only), and no limit (`accountrelaunch.go:58-67`, `accountrelaunch.go:155-158`).
- Card 4 `limitActionOf`: every arm reachable. A failed switch, a relaunch, a switch that moved nothing, and a declined relaunch through `errRelaunchDeclined` (`accountrelaunch.go:175-179`) all occur. The declined fact is only ever true in `switchAccountAtLimit`, as the card says.
- Card 11 `sliceReason`: every arm reachable. These are an unreadable count, a short file, a file that could not be statted, an earlier read that is not older than the change, and the rest (`claudeengine/batchingnudge.go:499-523`). The unstatted arm is reachable only through a race or a failing stat, and the original already guards it.
- Card 16 `sliceReason`: every arm reachable. The unrecorded-read arm is reached once `awaitRollout`'s bound passes, as the row `LineRangeReadWithoutItsItemAtTheBoundIsSilent` shows. The unresolved-path, count, stat, short and read-again arms are all reachable (`codexengine/batchingnudge.go:533-563`).
- Card 17 `sandboxProbeAnswer`: every arm reachable. These are started (exit 0), context ended (timeout), no exit error (missing executable), negative exit code (signalled), and cannot start with or without output (`codexengine/sandbox.go`, the err branch of `runSandboxProbe`).
- Card 1 `bareEngine`, missing-fork-audit branch: reachable through `Wait`, then finalize on `OutcomeDone` with `ForkSubagents` set, at `wait.go:2066-2069`. That is the only `ForkAuditor` assertion in production, so hiding it reaches the one site.
- Card 1 `bareEngine`, missing setup guide: reachable. `startupsetup.go:57` is the one site.
- Card 1 `bareEngine`, missing `InterruptGuard`: reachable. The sites are `interruptguard.go:34,72,198`, `run.go:1373,1396`, `send.go:392` and `session.go:419`, and the hider hides the capability at every one of them, so no site is left unguarded.

**Findings**

1. **LOW**, class `consistency`, card 3 (`03-root-turn-end-rule.md`, `turnEndFacts`/`chooseTurnEnd` and its table rows).
   - Summary: the "waiting turn end recorded" fact is always true where `chooseTurnEnd` runs. Its false arm, and the `TestChooseTurnEnd` rows that cross "turn end recorded" against the other facts, guard a state that cannot occur.
   - Evidence:
     - `recordWaiting` sets `waitingTasks` at `wait.go:1196`, and `waitingTurnEnd` is set right after it at `wait.go:1058`.
     - Every path that clears `waitingTurnEnd` clears `waitingTasks` with it: `wait.go:1047`, `1067`, `1085-1086` and `accountrelaunch.go:196`.
     - The paths that clear only `waitingTasks` (`wait.go:1079`, `1283`, `1291`, `1295`) leave the list empty, and `expiredTurnEnd` then returns early at `wait.go:1268-1270`.
     - The card fills the facts only after that early return. So a non-empty waiting list always has a non-nil `waitingTurnEnd`.
   - The check `run.waitingTurnEnd == nil` at `wait.go:1287` already exists today; the card moves it into the new rule and gives it table rows.
   - Fix: drop the fact and its rows, so the ungated, file-missing, shells-past-bound case holds. Or keep it as a fail-loud wiring guard in `expiredTurnEnd` rather than a rule arm with test rows.

Outside this lens: card 6's "attach to the finished run" step reaches `AttachGated` after `Wait` has finalized Done and run its cleanup. That candidate is no longer attachable: `dispositionCandidate` (`attach.go:530-560`) treats a terminal record as respawn-eligible, or the run dir is gone. That is a claim to check against the code, which belongs to the handler or another lens.

Tool calls:
1. Searched production files for capability type assertions (`ForkAuditor`, `SetupScreenGuide`, `InterruptGuard`) and read `wait.go:2055-2080`, to check that each hidden-capability branch is reachable and that no capability site recurs unguarded. My context held only the finalize assertion site.
2. Searched for the writers of `waitingTurnEnd` and `waitingTasks`, to test whether card 3's "no turn end recorded" state can occur. My context lacked those writers.
3. Read `wait.go:1040-1090` and `wait.go:1180-1200`, to confirm the two fields are set and cleared together. My context lacked that span of `pollEventsTick` and `recordWaiting`.

I created no throwaway repositories.
