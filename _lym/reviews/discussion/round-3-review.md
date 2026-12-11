---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "D1 now names the intake agent and its stencil as a tented caller of `lym board intake close`, takes one outcome (tenting disables the close and the operator runs it from a host shell), decides `lym board intake import`'s close and Finalize's landing the same way, and states where the landing runs with the code it rests on (`lym loom step`, `spawnDetachedDrive`). Scope's In list, the tier0 criterion and the stencil Review criterion cover the refusals, and the old Open risks line is gone. The new Open risks line on the halted run's lock is raised as F7."
  - id: F2
    status: open
    answer: "The new-directory probe and the cited departure are in, but D4's checks still run only at a session launch and a code run. A revival starts a tent with no guarded-path probe, so a tent whose grant reaches the new directory still starts. Carried as F6."
  - id: F3
    status: resolved
    answer: "D2 now has reed hand the rewrite the strand's GUID, finds the run with `findRunByStrand`, and takes the account from claudeengine's launched-account record (`account.json`, written at every launch by `claudeengine.go` and read by `readLaunchedAccount` in `internal/shuttleengine/claudeengine/accountenv.go`). A strand no shuttle run started takes the account a launch would get now."
  - id: F4
    status: resolved
    answer: "D8's receiver bullet now writes `RunState.Tented` in the run record the strand's GUID finds, false on the no-tenter and switch-off paths and true when the line is wrapped, and the acceptance criteria hold both revived-receiver rows."
  - id: F5
    status: resolved
    answer: "D6 caps the host-naming kinds at one line per kind a UTC day per destination, counts the rest for the next day's first line, bounds the program-chosen text accordingly, and the Constraint says a `new_hosts` event names a host. The dobby-tick criterion holds the cap."
findings:
  - id: F6
    carries: F2
    severity: BLOCKING
    class: consistency
    location: _lym/discussion/decision-record.md:208
    summary: "D4's read check runs at a session launch and a code run only, but a revival through `RevivalWrap` starts a tent with no guarded-path probe: `revivalLine` in `internal/shuttleengine/tenter.go` calls `checkStart(confinement, paneDir, nil, ...)`. A resume after a reboot or a policy change approved since the last launch therefore starts a tent whose grant reaches the new credential directory, and D4's Bound line `a tent that can read it does not start` is false for it. That reading is outside the declared PATTERN-tent-exits carve-out, which excuses only a token an older lym writes mid-session. D4 also cites the declared text as `no lym credential readable in a tent`, a fragment that drops the carve-out the declared text itself holds, so the window is not a departure from it."
    fix: "In D4's check paragraph (lines 208-213), name the revival start beside the session launch check and the code-run check: the check start `RevivalWrap` makes before it wraps a revived line probes the same reads, the new directory and anything under it and the old-place token files and gh's `hosts.yml`, and a revival whose tent can read one refuses with the same way forward and replays nothing. Today `revivalLine` passes no guarded paths to `checkStart` and has no Runner, so the plan must give it the credential paths itself; unverified that `tenting.Confinement.Check` can probe read access today, which D4 already needs for the launch check. In D4's Bound (lines 215-219), say the check probes at every launch, code run and revival, and replace the departure sentence: quote the declared text whole, `no lym credential readable in a tent but one an older lym writes mid-session`, and state that the old-place window is the case its carve-out names, not a departure from it. In the tier1 launch-check acceptance criterion (lines 435-437), add a row: a revival whose policy's grants reach the new directory refuses."
  - id: F7
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:403
    summary: "D1's way forward for every tented landing is that the operator runs `lym loom step` from a host shell once the marked landing halts the run at Finalize, but the Open risks line `That a run halted at Finalize releases its run lock, so a host-shell lym loom step is not refused as busy, is unread (D1).` leaves the fact that way forward rests on for Plan to find out. If the host step is refused, or does not rerun Finalize on a halted run, no run in a tented hub can land. The lock half is readable now: the run lock is the one `shedengine.Shed` acquires around each Run and Step (`LockPath` in `internal/shedverbs/spec.go`), and `internal/loomcli/arm.go` probes it with `lock.TryAcquireWriteLock`, so it is free once the halting step returns."
    fix: "Settle the fact in D1 and drop the Open risks line at line 403. In D1's landing bullet (lines 101-103), state that the run lock is taken around each Run and Step (`internal/shedverbs/spec.go`, `Spec.LockPath`) and is free once the step that halts returns, so a host-shell step is not refused as busy. Also state which halt the refusal records (a `runfsm` Halted state: blocked, failed or awaiting) and what the operator's host-shell `lym loom step` does on a run halted that way: whether it reruns Finalize directly or first needs the halt cleared, naming the verb and the code it rests on. Unverified: this review did not read how `lym loom step` acts on a run halted at Finalize (`internal/runfsm/state.go`, `internal/shedverbs/step.go`). If the step does not rerun Finalize, name the verb the operator runs instead in the refusal's way forward, in D1's Bound (line 134) and in the tier0 criterion at lines 460-461."
---

### [BLOCKING] D4's read check skips the revival start

**Location:** `_lym/discussion/decision-record.md:208`

**Issue:** The round-2 fix added the probe of the new credential directory itself, and named the old-place window as bounded.
It left the revival path unchecked.
Every reed, batten and area revival goes through `RevivalWrap`,
and its `revivalLine` (`internal/shuttleengine/tenter.go`) makes a check start of tenter with no guarded paths;
only `Runner.checkSessionStart` passes `guardedPaths`.
A hub resumed after a reboot, or after the operator approves a widened policy, so starts tents that no read check has seen.
A tent whose grant reaches the new directory then reads lym's GitHub and Slack tokens,
which the declared `PATTERN-tent-exits` text forbids: its carve-out covers only a token an older lym writes mid-session.
D4's Bound sentence that such a tent does not start is false for a revival.
The departure sentence also quotes the declared text without its carve-out,
so it calls the old-place window a departure when the declared text already allows it.

### [BLOCKING] D1's landing way forward rests on an unread fact

**Location:** `_lym/discussion/decision-record.md:403`

**Issue:** The new D1 landing bullet halts every tented run at Finalize and sends the operator to `lym loom step` from a host shell.
The record leaves whether that step can take the halted run to the Open risks section,
which the rubric's deferred-research rule names as a finding: Plan would find out, and a wrong answer leaves no tented run able to land.
The run-lock half is readable today, since the shed takes the lock around each Run and Step.
What remains is what the host-shell step does on a run halted at Finalize, which the record must state with the code it rests on.
