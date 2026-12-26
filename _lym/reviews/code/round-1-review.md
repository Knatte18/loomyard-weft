---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/peerengine/gaming.go:164
    summary: "A count picked while a listed program runs does not hold until that program ends: a restarted Windows feed or a report gap of three minutes drops it."
    fix: "Tie the override to the program's start and the pick's time, not to the report before. (1) In `lymnet/peerengine/cpushare.go` add `ChosenAt time.Time` with the tag `json:\"chosen_at,omitzero\"` to `ShareSettings`; `SetGaming` in `gaming.go` sets it to `now.UTC()` whenever `change.Threads` is not nil. (2) Add an optional whole number of seconds `age`, how long the reported program has run, to the JSON `ParseGamingReport` reads, and carry it in `GamingReport` so that an absent age stays distinguishable from 0. (3) In `ReportGaming`, when the report names a program with an age, set `Overridden` to: `ChosenAt` is not zero and is not before `now` minus the age. When the report carries no age, as from an earlier host script, keep today's rule. Keep the block in `SetGaming` that sets `Overridden` at once. (4) In `lymnet/peerengine/windowshost.go`, have `Get-Playing` also read `CreationDate` from `Win32_Process` and keep the earliest start among the listed processes that carry the returned name, which means it can no longer return at the first match; `Send-Playing` adds the age in seconds, computed at each send. A pick then survives the empty first report of a restarted feed, since the next report restores the override. Update the comments of `GamingState.Overridden`, `ReportGaming` and the host functions. Extend the existing step table in `internal/peercli/cli_test.go` or the flow in `lymnet/farmserve/watchshare_test.go`, and add no new test function. Unverified: how the PowerShell behaves, since no Windows machine is at hand, and how far the WSL clock drifts after a sleep of Windows."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/peerengine/cpushare.go:208
    summary: "A `host-cpus.json` that does not decode stops every host report, every `lym peer gaming` change and the share view, and nothing replaces the file."
    fix: "In `readHostShare` in `lymnet/peerengine/cpushare.go`, return the zero `HostShare` and no error when the file does not decode, and keep returning every other error. `readUnlocked` in `lymnet/internal/records/records.go` wraps the decode error with `%w`, so `errors.As` finds a `*json.SyntaxError`, which an empty or cut file gives, and a `*json.UnmarshalTypeError`. The next report then replaces the file: `writeUnlocked` skips the merge of unknown keys when the old bytes are no valid JSON. Say in the function's doc that a file that does not decode counts as no report. The peer record itself stays strict."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: lymnet/peerengine/policy.go:165
    summary: "A count picked while a listed program runs also lifts gaming mode's slot limit, so pressing `q` to hold the farm back further gives it all its run slots."
    fix: "The added decision says that the picked count wins until the program ends, and says nothing of the slots. Two choices. Accept it: change nothing, since `docs/gate-farm.md` and the change description already state it. Or keep the slot limit while the program runs: in `policyOf` in `lymnet/peerengine/policy.go` set `policy.Gaming.Slots` whatever `Overridden` says, change the wanted pool of the row `--threads 0` with `game.exe` running in `internal/peercli/cli_test.go` from 4 to 1, and correct the sentences on slots in `docs/gate-farm.md` (`with all the farm's slots`), `lymnet/farmserve/doc.go` (`It names none once the operator chose a thread count`), the comment of `GamingState.Overridden`, and the doc and output of `gamingLine`."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerengine/windowshost.go:331
    summary: "When a feed run that held fewer CPUs was killed and the operator has since chosen every thread, the next run never clears the old CPU sets, so Windows keeps the limit."
    fix: "In `Update-Preference` in `lymnet/peerengine/windowshost.go`, drop the clause on `$gaming.settings.limits`, so that the condition is `$wanted -ne $gaming.held` alone. `held` is null at the start of a run, so the first round with settings sets the preference once also when it is empty, just as `Update-LinuxCpus` already does for the Linux hold; `Set-Preference` with no CPUs does not throw when `vmmemWSL` is absent. Then remove `Limits` from `GamingWatch` and `ReportGaming` in `lymnet/peerengine/gaming.go`, and its value in the wanted `GamingWatch` in `internal/peercli/cli_test.go`. Rewrite the two sentences on limits in the comment of `farmGamingFunctions`, and say in the section `Gaming mode on a WSL farm` of `docs/gate-farm.md` that a script that starts also clears a CPU preference left on `vmmemWSL`. Unverified: the behaviour on Windows, which no test runs."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: lymnet/peerengine/windowshost.go:361
    summary: "The follower is a `wsl.exe` session that keeps the distribution up, so closing the farm window now stops the farm only at the feed's next look, up to a minute later."
    fix: "In `farmFeedMode` in `lymnet/peerengine/windowshost.go`, move the line `Invoke-Logged 'Look for the farm window' {$gaming.open=[bool](Get-Window)}` and the `break` after it out of the `if($minutely)` block, to the top of the loop, so that each round of 5 seconds looks. `Get-Window` is a CIM query and starts no process, so PATTERN-daemon-wakeups still holds. `Stop-Follower` after the loop then releases the distribution within seconds. In `_lym/landing/summary.md`, step 6 says to wait a minute; leave that text, since a later session writes it anew. Unverified: how soon WSL stops the distribution once its last session ends."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/watchshare.go:141
    summary: "While the farm user has no process, its slice has no cgroup, and the window reports the parent's CPUs as the farm's Linux share and adds `THIS DIFFERS`."
    fix: "In `SliceMeter.Read` in `lymnet/farmserve/watchshare.go`, stat the slice's own directory under the root before `effectiveCPUs`. When it does not exist, set `Fault` to an error that says the farm user runs no process now. `heldLines` then prints that cause and leaves Linux out of the comparison. Keep the fallback to the parent for a slice directory that exists and has no `cpuset.cpus.effective`, which is a slice with no limit of its own. The test in `watchshare_test.go` makes the slice directory, so its first readings stay as they are."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: cmd/lym/farmwatch.go:39
    summary: "The view re-execs onto a replaced `lym` without giving the terminal its mode back, so the new process takes the changed mode for the original and restores that."
    fix: "In `farmWatchCommand` in `cmd/lym/farmwatch.go`, when the view takes keys, set `pane.Check` to a function that calls `CheckWith` on one `selfexec.New()` watcher made before the pane runs. Its `beforeExec` is the `restore` function `startFarmShare` returned, and its `failed` puts the single-key mode back through `readKeysSingly(os.Stdin)`. `Pane.Check` nil means the pane's own check, so leave it nil when no keys are taken. `internal/selfexec` is already imported by `cmd/lym/farm.go`."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/watchshare.go:70
    summary: "Digits inside a terminal escape sequence count as typed, so Delete leaves `3` and Ctrl-Right leaves `15` in the count that Enter then chooses."
    fix: "In `ShareKeys.Press` in `lymnet/farmserve/watchshare.go`, keep in an unexported field whether an escape sequence is open. After `keyEscape`, a following `[` or `O` opens one, and every byte is then ignored up to and including the first byte from 0x40 to 0x7e. Any other byte after `keyEscape` is taken as a key of its own. Extend the existing press of an arrow key and a corrected digit in `watchshare_test.go` with a Delete key, `\\x1b[3~`."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/watchshare.go:211
    summary: "With a gaming limit of as many CPUs as the count but other ones, the window says gaming mode has lowered the count, though only the CPUs moved."
    fix: "In `gamingLine` in `lymnet/farmserve/watchshare.go`, before the last return, add a case for `len(view.InForce) == len(view.Remembered)` that says gaming mode has moved the farm to those CPUs, named through `threadsText`, since the program runs."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/peercli/gaming.go:93
    summary: "While a chosen count stands in gaming mode's place, `lym peer gaming` still names the program that has it on and does not say that gaming mode changes nothing."
    fix: "In `runGaming` in `internal/peercli/gaming.go`, add a key `overridden` to the result: true when `policy.GamingProgram(now)` is not empty and `policy.Gaming.Overridden` is true, with one `time.Now()` for both keys. `PolicyGaming` embeds `GamingState`, so the field is reachable. Describe the key in `internal/peercli/doc.go` beside `running`. If the slot choice of finding F3 goes the other way, the wording must say that only the CPUs are overridden."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/peerengine/gaming.go:37
    summary: "Five comments and one doc line still describe the behaviour before the change."
    fix: "Correct each. `lymnet/peerengine/gaming.go:37`: an empty `CPUs` means no limit, not every CPU. `lymnet/peerengine/block.go:42`: the thread count and its order stay after a leave too. `lymnet/peerengine/windowshost.go:54`: the feed mode also holds the farm to its thread count. `lymnet/peerengine/doc.go:147`: the hold is lifted when the script first reads settings that name no limit, not gaming mode's settings alone. `lymnet/farmserve/modes.go:221` and `docs/gate-farm.md:607`: the view no longer redraws at most once a second, since a key or a change of the share draws it at once."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/peercli/gaming.go:73
    summary: "On a machine that is no WSL farm, `--threads` is refused with a text that speaks of gaming mode alone."
    fix: "In both refusals of `runGaming` in `internal/peercli/gaming.go`, open with the thread count and gaming mode, as in `the farm's thread count and gaming mode are kept by the Windows script of a WSL farm with a farm user`. Keep each way forward as it is, since `internal/peercli/cli_test.go` asserts `lym peer slots` and `lym peer join --farm-for all`."
---

The diff builds what the three added decisions ask for: one remembered count, lym's choice of CPUs by cache and core, and gaming mode that only lowers.
Two MEDIUM findings remain, on a pick that is dropped early and on a cache file that can block everything.
No PATTERN entry is broken.

The offline tests of `lymnet/peerengine`, `lymnet/farmserve`, `internal/peercli` and `internal/statuspane` pass on this tree: 569 passed, none failed.
The Windows script was read as code and never run.

### [MEDIUM] A pick made during a program can be dropped before the program ends

**Location:** `lymnet/peerengine/gaming.go:164`, `lymnet/peerengine/windowshost.go:287`

**Issue:** The decision says a count picked while a listed program runs "wins until that program ends".
The override lives in `GamingOn`, which each report writes anew.
A feed run that starts has no settings yet, so `Update-Playing` skips `Get-Playing` and its first report names no program.
`ReportGaming` then clears `GamingOn`, and the next report names the running program with no override, so gaming mode lowers the farm again.
Running the Windows script, or turning the farm on while it is on, restarts the feed this way.
The same happens when more than three minutes pass between two reports, as when Windows sleeps, since the override is kept only while `now.Before(before.Until)`.
A pick made in the seconds before the host has reported the program is not marked at all.

### [MEDIUM] A host report file that does not decode blocks the count, gaming mode and the view

**Location:** `lymnet/peerengine/cpushare.go:208`

**Issue:** `takeHostShare` reads the old file before it writes the new one and returns the decode error.
`ReportGaming` then fails at every report, so the script gets no settings, and `SetGaming` refuses every change.
The share view shows only the error.
The file is a cache that the next report could replace, but no report gets that far.
`WriteFile` renames without a sync, so a WSL that is stopped hard can leave an empty file.

### [LOW] A pick during a program also gives the farm its slots back

**Location:** `lymnet/peerengine/policy.go:165`

**Issue:** `policyOf` leaves out gaming mode's slot limit once a count was picked.
With `--cpus 16-31 --slots 1`, an operator who presses `q` during a game gets a smaller CPU share and the whole slot pool.
The decision speaks of the count alone, but it also calls gaming mode's setting "its one limit", so both readings are possible.

### [LOW] CPU sets left by a killed feed run stay after the operator chose every thread

**Location:** `lymnet/peerengine/windowshost.go:331`

**Issue:** `Stop-Feeder` kills the feed with no clean-up, and a crash does the same.
If every thread is chosen before the next run reads the settings, `limits` is false and `held` is null, so the condition is never met.
Linux gets every CPU while `vmmemWSL` keeps the old sets, and the window shows `THIS DIFFERS` until another count is picked.

### [LOW] Closing the farm window stops the farm up to a minute late

**Location:** `lymnet/peerengine/windowshost.go:361`

**Issue:** `Start-Follower` keeps a `wsl.exe` session open, which holds the distribution up as the window's own session does.
The feed looks for the window once a minute, so the follower outlives a closed window by up to that long.
The window's first line says that closing it stops the farm.

### [LOW] The Linux line shows the parent's CPUs when the farm user runs nothing

**Location:** `lymnet/farmserve/watchshare.go:141`

**Issue:** `effectiveCPUs` goes to the parent on any missing file, also when the slice itself is gone.
With no farm server running, a farm held to 24 threads reads as 32 in Linux, with `THIS DIFFERS` below it.

### [LOW] A re-exec of the view loses the terminal's own mode

**Location:** `cmd/lym/farmwatch.go:39`

**Issue:** The pane replaces the process when `lym` is replaced on disk, and an exec runs no deferred `restore`.
The new process reads the single-key mode as the mode to restore.
In the farm window this is harmless, since its script only starts the view again.
A person who runs `lym farm watch -window` in a terminal of their own is left with no echo.

### [LOW] Digits of an escape sequence are taken as typed

**Location:** `lymnet/farmserve/watchshare.go:70`

**Issue:** `Press` clears the typed text at Escape and then takes the rest of the sequence as keys.
Delete, Home, the function keys and Ctrl with an arrow all send digits.
The stray digits show on the screen, but the next Enter chooses them.

### [LOW] The window says lowered when only the CPUs moved

**Location:** `lymnet/farmserve/watchshare.go:211`

**Issue:** `cpusInForce` takes a gaming limit that names as many CPUs as the count.
With a count of 16 on CPUs 16-31 and a limit of `0-15`, the line reads "has lowered it to 16 threads".

### [LOW] The verb does not say that gaming mode is overridden

**Location:** `internal/peercli/gaming.go:93`

**Issue:** `running` is documented as the program that has gaming mode on.
After a pick it still names the program, while the farm keeps the picked count.
The farm window says that gaming mode waits, and the verb gives no sign of it.

### [LOW] Comments and one doc line describe the earlier behaviour

**Location:** `lymnet/peerengine/gaming.go:37`

**Issue:** The change gave an empty CPU list, the feed mode, `Leave` and the view's redraw a wider meaning.
The places listed in the fix still state the old one.

### [NIT] The refusals of the verb speak of gaming mode alone

**Location:** `internal/peercli/gaming.go:73`

**Issue:** The verb now also sets the thread count, and an operator who passes `--threads` gets a refusal about something they did not name.

## Rejected

- `lymnet/testkit/farmkit/hostcpus.go` as a stand-in that PATTERN-test-stand-ins forbids (lens code-affected-set, BLOCKING or MEDIUM):
  the CPU listing is input to the choice of CPUs, in a format that `peerengine` alone writes, through its host script, and alone parses.
  The kit builds it through the real `ParseGamingReport` and scripts no answer of Windows.
  What the real script sends stays unproven, and the change description lists that among the steps to check by hand.
- The override lost to a report gap as a finding of its own (lens code-correctness, F3): merged into F1, since one fix settles both.
- The comments of `block.go`, `windowshost.go` and `doc.go` as findings of their own (lens code-affected-set, 2 and 5): merged into F11.

## Answers to the focus questions

- **Gaming mode against the count:** it never raises the number of threads, also with a limit that is no subset.
  A limit of more CPUs than the count is left out whole, as the docs say, and one of slots alone lowers the slots.
  `Record.Pool` and the policy share one rule.
  F9 and F3 are what remains.
- **The pick that wins:** two overlapping programs and a change in the same call as `--threads` behave.
  Restarts, a report that runs out and a pick made early do not: F1.
- **The host script:** the structure offsets, the argument quoting, the reads after an absent `vmmemWSL` and a follower that dies or stays silent are right as read.
  A chosen count is applied anew after a restart, since a new feed run holds nothing yet.
  F4 and F5 are what remains.
- **Delay:** a pick wakes the follower within about a second, and the same round sets Windows and Linux and reports back, also with an empty program list.
  The minutely steps can hold it up for some seconds.
- **What the window reports:** each figure is read back, except the slots offered, which come from the policy the server follows.
  F6 is the one false reading.
- **Picking CPUs:** uneven caches, cores without siblings, more than 64 CPUs, small counts, uneven quarters and a partial order come out right.
  A stored count too large for the machine means every CPU.
  Only the host report file can make the view fail: F2.
- **Who can change the count:** no farm mode or host report changes it, and the window takes no keys under a strand.
  F7 covers the terminal mode.
- **Old and new builds:** earlier settings and an earlier script keep working, and a new script with an earlier `lym` fails its reports, as the change description says.
  A test holds each line of the setup script to cmd's 8191 characters.
- **Records of the change:** the docs, PATTERN files and help match the code, apart from F10, F11 and F12.
