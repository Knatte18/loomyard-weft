---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    carries: F3
    location: lymnet/peerengine/policy.go:165
    summary: "A count picked while a listed program runs still lifts gaming mode's slot limit, which the arbiter's ruling keeps, and the texts and one test row still say so."
    fix: "The ruling recorded on finding F3 says: \"Keep gaming mode's slot limit while the listed program runs, also after a thread count was picked: the pick overrides gaming mode's CPUs only.\" Build it so. (1) In `policyOf` in `lymnet/peerengine/policy.go`, drop the `if !record.GamingOn.Overridden` condition and set `policy.Gaming = &PolicyGaming{GamingState: *record.GamingOn, Slots: record.Gaming.Slots}`. Leave `gamingHolds` and `cpusInForce` as they are, since they decide the CPUs alone. (2) In `internal/peercli/cli_test.go:529`, the row `--threads 0` with `game.exe` running wants the pool 1 in place of 4. (3) In `docs/gate-farm.md:209-210`, replace the sentence that says `with all the farm's slots` and `gaming mode changes nothing until that program ends`: the count is in force at once in place of gaming mode's CPUs until that program ends, and gaming mode's slot limit stays. (4) In `lymnet/farmserve/doc.go:314`, delete the line `It names none once the operator chose a thread count while the listed program runs.` (5) In `lymnet/peerengine/gaming.go`, have the comment of `GamingState.Overridden` (line 49) say that the count stands in place of gaming mode's CPUs until the program ends, and that its slot limit stays. Make the same correction where the comments of `gamingHolds` (line 86), `SetGaming` (lines 94-95) and `ReportGaming` (line 156) say that a count stands in gaming mode's place, and in `lymnet/peerengine/doc.go:30`. (6) In `gamingLine` in `lymnet/farmserve/watchshare.go:249`, have the overridden case say that only gaming mode's CPUs wait, for example `Gaming mode's CPUs wait: the count was chosen while game.exe runs, and stands until it ends.`, and have its doc comment (line 242) say that the line is about the CPUs and that the slot limit holds either way. Change the two wanted lines in `lymnet/farmserve/watchshare_test.go:151` and `:169` to the new text. (7) In `internal/peercli/doc.go:59` and in the help of the gaming verb in `internal/peercli/cli.go:354-355`, say that `overridden` means the chosen count stands in place of gaming mode's CPUs and that its slot limit still holds. Add no new test function."
prior:
  - id: F1
    status: resolved
    answer: "`chosenSinceStart` compares `ChosenAt` with the program's start, so an empty first report, a gap over three minutes and a pick before the first report all keep the pick. The flow in `watchshare_test.go` holds the first two and a program that starts anew. The PowerShell half was read and not run."
  - id: F2
    status: resolved
    answer: "`readHostShare` takes a syntax or type error as no report and returns every other error, and `takeHostShare` then replaces the file."
  - id: F3
    status: open
    answer: "The ruling keeps the slot limit, and `policyOf` still drops it while `Overridden` is set. No commit of the range builds the ruling."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: "The `overridden` key is there and described. Its wording changes with the carried slot finding."
  - id: F11
    status: resolved
  - id: F12
    status: resolved
---

One prior finding stays open: the ruling on the slot limit is not built.
The other eleven are resolved, and I found no new blocking defect in the changed hunks.

The tier0 tests of `internal/peercli`, `internal/statuspane`, `lymnet/peerengine` and `lymnet/farmserve` pass on this tree: 569 passed, 0 failed, 26 skipped.
Nothing of the Windows script was run; I judged it by reading it.

### [LOW] A picked count still lifts gaming mode's slot limit

**Location:** `lymnet/peerengine/policy.go:165`

**Issue:** `policyOf` sets `policy.Gaming.Slots` only while `Overridden` is false.
With `--slots 1`, a pool of 4 and `game.exe` running, a pick therefore gives the farm all 4 slots, also when the pick lowers the thread count.
The ruling keeps the slot limit and lets a pick override gaming mode's CPUs only.
The row `--threads 0` in `internal/peercli/cli_test.go:529` asserts the old pool of 4,
and `docs/gate-farm.md:209`, `lymnet/farmserve/doc.go:314`, `lymnet/peerengine/gaming.go:49`, `internal/peercli/doc.go:59`, the verb's help and the window's line describe the old behaviour.

## Verdicts on the focus

**Lifetime of a picked count**

- Restarted feed whose first report names no program: that report clears `GamingOn`, and the next one restores the override from `ChosenAt` and the age.
- Report gap over three minutes: the same comparison restores it.
- Pick before the program was first reported: it stands when it was made after the program started, less the delivery delay of the report.
  A pick within a few seconds of the start can be taken as earlier than the start.
- Two overlapping programs: `Get-Playing` stays with the program it told of.
  Once that one ends, the other is judged by its own start, so a program started after the pick has gaming mode on.
  A feed that restarts meanwhile may name the other program first.
- No program age: the report before decides, for the same program and while that report counts.
  An empty report or a gap then ends the override, as the comment of `ReportGaming` says.

**A `host-cpus.json` that does not decode**

- Reports, `lym peer gaming` changes and the share view keep working for an empty file, a cut file and a value of a wrong JSON type.
  The next report replaces the file, since a write merges no keys from bytes that are not JSON.
- Other read errors are still returned, and the peer record stays strict.
- Bound: a well-formed file whose `at` is no timestamp still fails, since `time.Time` returns an error of neither matched type.
  A cut file cannot take that form, and only lym writes the file, so I raise no finding.

**The slot limit and its texts** do not agree with the ruling; see the finding.

**The Windows script**

- `held` is null at the start of a run, so the first round with settings sets or clears the preference on `vmmemWSL` once.
- The farm window is looked for at the top of every round.
  The feed and its follower so end within about five seconds of its closing, plus the step then running, of which the status handover may take up to 50 seconds.
- The new looks each round are a CIM query and calls into `kernel32`, which start no process, so `PATTERN-daemon-wakeups` holds.
  Compiling the C# class happens once in a run.
