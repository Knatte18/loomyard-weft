```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each changed function and branch of the diff by hand, using concrete inputs.

**What I checked**

**`runBuild`** (`internal/gatecli/build.go:53-72`)
- The first attempt is refused because the shell could not start or the memory cap refused it. It returns the refusal with ok=false and `buildDone` stays false, as before. Correct.
- The build exits 0. `buildDone` is set, no runner crash is recorded, one record is written and the tier runs. Correct.
- The build exits 1. `crashSignalOf(1)` is "", so there is no rerun; `buildFailure` and `buildExit=1` are set. Correct.
- The build times out. `attemptBuild` sets exit to 1 before the record is built, so there is no crash and no rerun. Correct.
- The build crashes with exit 134 and its rerun exits 0. The first record carries runner_crash SIGABRT, the second carries rerun, and the result is ok. Correct.
- The build crashes with 134 twice. Both records are written. `buildFailure` is the rerun's log and `buildExit` is 134. Correct.
- The build crashes with 134 and the call is then cancelled. `buildCrash` returns "" because `ctx.Err()` is set, so there is no rerun. Correct.

**`rerunCrashedBuild`** (`build.go:87-107`)
- The context ends during the delay. It returns false, and the first record's failure stands. Correct.
- `rerunDelay` is 0. The timer fires at once. Correct.
- The rerun's `attemptBuild` returns a refusal. It returns false and the crash stands, but the refusal reaches only `logger.Warn`. Stderr has already announced "running it once more", and neither stderr nor any log says the rerun never ran. **Finding 1.**
- The call is cancelled while the rerun runs. The record is marked Abandoned, `buildCrash` returns "", and the exit code from `TierExitCode` stands. Correct.

**`attemptBuild`** (`build.go:117-168`)
- The preface is nil: `bytes.Buffer.Write(nil)` does nothing. A preface is set: the log opens with the rerun line. Correct.
- The shell dies of SIGSEGV with no exit code. `TierExitCode` gives 139, so it now counts as a crash and gets a rerun. Before this change it read as 1. This is the intended change. Correct.
- The shell is killed by SIGKILL at the memory cap. That is not a crash signal, so it reads as 1 with no rerun. Correct.

**`judgeBudget`, new loaded branch** (`budget.go:151-156`)
- The rerun is non-nil here because the void branch above has already returned. hostBusy=0.5 is at the threshold (`&gt;=`) and gives a notice; 0.45 gives a finding.
- A farm rerun has hostBusy 0, so it gets a finding.
- A rerun under the budget takes the RerunUnder branch first, whatever the load. Correct.

**`budgetRerun`** (`budget.go:282`, `314-317`)
- The rerunner returns a cause, as the farm and local both being unable to run does. The after-probe is skipped and the result is void. Correct.
- The rerun ran on the farm (`again.record.Host` is "kiln"). hostBusy stays 0, which is correct, but the before-probe still spent a 1 s window whose reading is thrown away. **Finding 2.**
- The farm falls back to this machine. Host is "", so the probe applies. busyBefore was read before the farm attempt, possibly minutes earlier, not "just before" the local rerun. The result only becomes more conservative, so it is no defect.

**`hostBusyShare`**
- A nil probe returns 0, which is correct.
- A cancelled ctx makes the probe return 0. The rerun is already void through `budgetRerunVoid`. Correct.

**`probeHostLoad`, `readCPUTimes`, `parseCPUTimes`, `busyShare`** (`hostload.go`)
- A missing file returns 0.
- A `cpu` line with 8 or fewer numeric fields is refused, because the parser needs the 8 fields through steal.
- Guest ticks are left out, which is correct.
- A counter that went back, or no ticks passed, returns 0 with false. Correct.

**`report`, the change to `budgetUnconfirmed`** (`run.go:838-840`)
- A `rerun-loaded` notice now sets `budgetUnconfirmed`, so `RecordsPass` does not carry the pass. Correct.

**`noticeLine`, rerun-loaded case**
- With a share of 0.8 the line renders "80%". Correct.

**Findings**

1. **LOW, design.** `internal/gatecli/build.go:100-103`, `rerunCrashedBuild`: when the crashed build's rerun cannot start, its refusal goes only to `logger.Warn`. Stderr has already printed "running it once more in …", but no stderr line, build log or failure report says the rerun never ran or why. The user sees the first crash stand after an announced rerun that left no trace. Evidence: `build.go:89-90` prints the announce line, and `build.go:100-103` logs the refusal and returns `buildAttempt{}, false` with nothing printed.

2. **LOW, design.** `internal/gatecli/budget.go:282`, `budgetRerun`: the before-probe always runs, so every budget rerun on the farm waits a 1 s `hostLoadWindow` whose share is then thrown away (`budget.go:315-317` keeps it only when `again.record.Host == ""`). The doc comment at `budget.go:270` promises the load only for a rerun on this machine. Evidence: `budget.go:282`, `budget.go:314-317`, `hostload.go:22`.

Tool calls: none.
