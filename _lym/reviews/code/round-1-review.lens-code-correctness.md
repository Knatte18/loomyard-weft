```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input.

**Cases run**

- `rerunOnFarm`, follow-up farm run succeeds (`again.fallback == ""`): it returns `again` and the lease is released later by `runFarm`. Correct.
- `rerunOnFarm`, follow-up refused with a `FarmRefusal`, so `runFarmAttempt` returns a fallback through the `err != nil` branch: `release()` runs, then the line is printed and the local re-run happens. `release` is a `sync.OnceFunc`, so the later `release()` in `runFarm` and its deferred call do nothing. Correct.
- `rerunOnFarm`, call cancelled during the follow-up: `runFarmAttempt` checks `ctx.Err()` before `err != nil`, so it returns `noVerdict` and no fallback. `budgetRerunVoid` then gives "the call was cancelled". Correct.
- `rerunOnFarm`, a fallback before `lease.Run` (toolchain unknown, request over the cap, missing dependencies): this also takes the local path. Correct, and wanted.
- `rerunOnFarm`, the local path succeeds: the line goes first in `local.log`, and `budgetRerun` appends `again.log` to the result, so the line is printed to stderr and written to the log, as `rerunAfterFarm` does. `hostOf` names this machine. `judgeBudget` gives a `RerunUnder` notice for 0.5 s against a 1 s budget. Correct.
- `rerunOnLocalSlots`, `acquireSlot` fails for a reason other than cancellation: this is a defect (F1).
- `rerunOnLocalSlots`, `acquireSlot` fails because ctx was cancelled: it returns "it took no slots"; checkBudget's caller sees the cancel. Correct.
- `rerunOnLocalSlots`, a tier that opts into the build runs it and the build fails: `runBuild` records the failure in `e.failed` and `buildFailure`, the cause is "the build on this machine failed", and the finding stands with `RerunVoid`. This matches `rerunAfterFarm`, except that the build's refusal is misreported (F3).
- `rerunOnLocalSlots`, a local re-run that cannot run: the first farm time still stands as a finding (F2).
- `rerunOnLocalSlots`, slots and env: `run.tier.Slots`, `lease.InheritEnv(e.env)`, and the untracked listing taken while the slots are held. Correct.
- `answerHandoff`, same version with `Slots` 0: joins. Same version with the same count: joins. Same version with another count: drains. Another version: drains, as before. Correct.
- `answerHandoff`, a handoff naming another count while the server already drains: `drain` does nothing a second time and the answer is `Draining`, so the start waits. A start naming no count gets the join refusal "the farm server is ending". Correct.
- `handOff`, two starts with different counts waiting on one draining server: the first takes the lock and serves. The second hands off to it, drains it (it has no active runs) and then serves. This ends after a bounded number of steps, with no livelock. Correct.
- `handOff`, a new start meets a server that predates the field: `DecodeHandoff` does not use `DisallowUnknownFields`, so `slots` is ignored and the server joins. A start that predates the field sends `Slots` 0, so it joins. Compatible both ways.
- `serveOptions`: `-slots 0` or a negative value gives `NamedSlots` 0 and the default count. `-slots 3` sets both fields to 3. A swapped restart reuses `opts.Args`, so it keeps `-slots`. Correct.
- `startFarmOverSSH` / `offersSlots`: config 0 starts nothing while a farm is connected; config 3 against a farm offering 2 starts one; config 3 against a farm offering 3 starts nothing. No clamp means a server always offers the count it was given, so this cannot churn. The background start still runs only while no farm is connected (`farmStartDue`). Correct.

**Findings**

**F1 — MEDIUM, design**
- **Location:** `internal/gatecli/farmroute.go` `rerunOnLocalSlots`.
- **Summary:** When `acquireSlot` fails for a reason other than cancellation, it writes a JSON error to `e.out` through `output.Err`, telling the user "re-run the same command", but the call goes on. The call later prints its own result, so stdout carries two JSON documents, and the real error text is replaced by "it took no slots on this machine".
- **Evidence:** `internal/gatecli/run.go:869-875` (`output.Err(out, …)` in `acquireSlot`), and `farmroute.go` `rerunOnLocalSlots` discarding the code.
- **Fix:** take the local slots through a path that returns the error instead of printing it, and put the error text in the void cause.

**F2 — LOW, design**
- **Location:** `internal/gatecli/farmroute.go` `rerunOnFarm`, the branch where `cause != ""`.
- **Summary:** When the local re-run cannot run either (no slots, or the local build failed), the re-run is void and `judgeBudget` still files the unconfirmed farm time as a finding with `RerunVoid`. The board says never to let an unconfirmed farm time stand. The cause is stated explicitly, so this falls under the focus's "explicit unmeasured cause".
- **Evidence:** `budget.go:127-131` (a void becomes a finding).

**F3 — LOW, design**
- **Location:** `internal/gatecli/farmroute.go` `rerunOnLocalSlots`, the `runBuild` branch.
- **Summary:** A build that `runBuild` refuses (the shell could not start, or the memory cap) comes back as a refusal with `ok` false and `buildFailed` unset. `rerunOnLocalSlots` drops the refusal and reports "the build on this machine failed", which names the wrong cause.
- **Evidence:** `build.go:57-62`.

**Tool calls**
1. Read `build.go` `runBuild` and `budget.go` `judgeBudget`/`rerunTime`, because the manifest lacked how a build failure and a void re-run behave.
2. Read `farmroute.go` `farmBuild` and searched for the users of `buildDone`/`buildFailure`, to check whether the local build changes later farm runs.

I created no throwaway repositories.
