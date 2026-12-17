```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to a goal point or added entry, and every goal point or added entry to a change.

**Decisions**
- G1: prune the heaviest packages, `internal/fabricengine` first, ranked by package time.
- G2: in each, merge narrow tests, drop tests whose coverage another test already holds, and move slow tests to a later tier.
- G3: stop when `internal/fabricengine` is within 30 s and the next two heaviest packages are within 60 s.
- A1 (parent, 2026-12-17): prune only, with no parallelising and no production change. Finish the pruning in hand, measure with three named calls, and land. The 30 s bar is retired.

**Per change**

| Change | Traces to |
|---|---|
| C1: fast-forward and origin-only parent commit become one merge | G1, G2 (merge), A1 |
| C2: `FETCH_HEAD` link check rides on the detached-head merge | G1, G2 (merge), A1 |
| C3: source-off-parent refusal and HEAD on another pair's branch ride on the conflict subtest | G1, G2 (merge), A1 |
| C4: merge-gone refusal writes the aborted record back, no extra merge | G1, G2, A1 |
| C5: each stage form's facts are read once for both nested repositories | G1, G2 (merge), A1 |
| C6: tented clean merge-in dropped | G1, G2 (drop), but the licence is not met for the tented answer; see S1 |
| C7: tented refused continue dropped | G1, G2 (drop), but the licence is not met; see S1 |

No change is untraced. No production file is touched, as A1 requires. There is no `Pattern-Departure:` trailer.

**Per decision**
- G1: C1 to C5 for `internal/fabricengine`, C6 and C7 for `internal/creelcli`. None for `internal/gatecli`; see S2.
- G2: C1 to C7. No test moves to a later tier. G2 lists that as one means among three, so this is no finding.
- G3: the 30 s bar is retired by A1. `internal/creelcli` is reported at 54.3 s, within 60 s. `internal/gatecli` is reported at 70.6 s, over it; see S2.
- A1: scope kept, and the change description reports a figure for each of the three packages.

**Findings**

**S1. MEDIUM, `scope`, `internal/creelcli/smoke_broker_hostruns_test.go:264`**
- **Summary:** the drop goes past G2, which licenses dropping only coverage another test already holds. No remaining test holds the tented merge's `unresolved` and `committed` answer fields.
- **Evidence, host side:** `internal/loomcli/brokerrun.go:190` writes `unresolved` into the run's answer, and the success answer is written at about line 197. The only fabric-merge row in `internal/loomcli/brokerrun_integration_test.go:78` is a merge-in refused for a missing host git policy.
- **Evidence, tent side:** `internal/fabriccli/tented.go:69` and `:98` decode `unresolved` and put it in the envelope. My search found no test file that names `runMergeStepTented`, `hostMergeAnswer` or `InstallHostMergeRunner`.
- **Evidence, named covering tests:** the commit message cites the host merge test and the merge core's tests. The first calls `fabricengine.HostMerge*` directly and the second calls the core rules, so neither crosses the broker. `internal/fabriccli/mergescenario_integration_test.go:112` and `verbdecisions_test.go:172` pin the untented envelope only.
- **Still held:** the smoke's remaining calls cover `conflicts` across the broker and the exit status of a successful continue.
- **Fix:** restore the one `unresolved` assertion on a tented continue, and assert `"committed":true` on the output of the existing tented continue, which costs no extra run.

**S2. MEDIUM, `decision`, `_lym/landing/summary.md`, the `internal/gatecli` bullet under "Design decisions"**
- **Summary:** G3 asks for the next two heaviest packages within 60 s. `internal/gatecli` is one of the three packages the description names as heaviest. It is unchanged and reported at 70.6 s.
- **Evidence:** the description's reason is that its farm tests "are being moved in a concurrent change". The decision record holds no such exemption: A1 retires only the bar for `internal/fabricengine`, though it also tells the run to finish "the pruning in hand" and land.
- **Fix:** leave the code in place and defer to the run's parent, who rules whether `internal/gatecli` is out of this run or files it as a board note.

**Tool calls (2)**
1. Searched `internal/loomcli`, `fabriccli`, `creelcli`, `strandbroker`, the shuttle packages and `cmd/lym` for the tented merge answer's fields and their tests. My context held only the head of `brokerrun.go` and one row of its test.
2. Read the recent git history of `internal/gatecli` and `internal/creelcli`, `lym board list` help, the first bytes of the T33 board entry and the gate config's package budget. My context lacked any record on `internal/gatecli`; none of it exempts that package.

I created no throwaway repository.
