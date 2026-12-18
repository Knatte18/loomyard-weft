---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-isolation.md:203
    summary: The PATTERN-test-isolation background still bans os/exec in every kit but lymbin, testmain, tmuxkit and llmkit, so the new execkit.go breaks the listed constraint as written
    fix: "In pattern/PATTERN-test-isolation.md, under the bullet that opens \"No non-test file under `internal/testkit/` imports `os/exec`\", add a fifth sub-bullet after the llmkit one: \"`internal/testkit/execkit` is also exempt from the `os/exec` ban alone, bounded to building the command a test starts itself and counting it as one process of the run; it starts nothing, and it refuses git, whose processes the cost measurement counts from git's own trace events.\" Leave the bullets for the other four kits as they are; the enforcement test and internal/testkit/doc.go already admit execkit."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/loop_test.go#loopLockHoldTime
    summary: The lock hold that must outlast the probe grace is now a bare 600 ms literal, cut loose from lock.ProbeGrace and only 350 ms past it, so the two re-exec subtests can pass on the probe-grace path they exist to rule out
    fix: "In internal/dobbyengine/loop_test.go (package dobbyengine, which already imports internal/lock), replace `const loopLockHoldTime = 600 * time.Millisecond` with `const loopLockHoldTime = lock.ProbeGrace + 350*time.Millisecond`, so the hold stays past the grace whatever ProbeGrace is and stays under a second at today's 250 ms. Unverified: that the tier0 `time.Sleep` scan in cmd/lym/tierpurity_test.go reads a constant built from another package's constant as under a second; the gate's tier0 run shows it."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-speed.md:123
    summary: The test-speed background names only exec.Command and CommandContext in the tier0 bar and only exec.Command("go", ...) in the coverage scan's out-of-process list, though both scans now also take the execkit forms
    fix: "In pattern/PATTERN-test-speed.md, change line 123's \"and no `exec.Command` or `CommandContext`\" to \"and no `exec.Command`, `CommandContext`, `execkit.Command` or `execkit.CommandContext`\", and change line 413's \"`os.Args[0]` or `exec.Command(\\\"go\\\", ...)`\" to \"`os.Args[0]`, or a command of the program `go` that `os/exec` or `execkit` builds\"."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: internal/testkit/doc.go:11
    summary: The testkit doc and the new test-speed bullet state that a test builds every non-git command through execkit, with no word for the internal/proc in-package tests an import cycle keeps on os/exec
    fix: "In internal/testkit/doc.go, after the line \"so the cost measurement counts the process and the wait.\", add \"The in-package tests of internal/proc keep os/exec: execkit imports costkit, which imports proc, so they cannot import the kit.\" In pattern/PATTERN-test-speed.md, append the same exception to the bullet at line 342 that opens \"A test builds every command it starts itself\"."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: PATTERN.md:77
    summary: To fit the entry's length cap the diff rewrote an untouched clause of the PATTERN-test-speed entry, dropping "which tests to write" and "shipped", which the Goal does not ask for
    fix: "In PATTERN.md's PATTERN-test-speed entry, restore \"which tests to write per the shipped test-economy rules\" in place of \"tests per the test-economy rules\". If PATTERN.md's headroom check then fails, drop the clause \", non-git processes via `execkit`, polls via `pollkit`\" from the entry instead, so the entry returns to its text at the merge base, whose length passed; the new bullet in pattern/PATTERN-test-speed.md already states the convention."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/moveaccount_integration_test.go:37
    summary: On Windows the test builds two execkit commands and starts one, so the run's process count gains two for one process
    fix: "In internal/orchcli/moveaccount_integration_test.go, choose the program before building: `name, args := \"cat\", []string(nil)`, then `if runtime.GOOS == \"windows\" { name, args = \"cmd\", []string{\"/c\", \"more\"} }`, then `caller := execkit.Command(name, args...)`, removing the second execkit.Command call."
---

### [BLOCKING] execkit breaks the testkit os/exec ban as its background states it

**Location:** `pattern/PATTERN-test-isolation.md:203`

**Issue:** The background of `PATTERN-test-isolation` says no non-test file under `internal/testkit/` imports `os/exec`.
It exempts lymbin, testmain, tmuxkit and llmkit, each "alone", and gives each a bound.
The diff adds `internal/testkit/execkit/execkit.go`, which imports `os/exec`, and admits it in `kitMayImport` (`internal/testkit/enforcement_test.go:265`) and in `internal/testkit/doc.go:9`.
The constraint's own text was not changed, so the new kit breaks a listed constraint as written.
The kit is needed for the Goal; only the rule text lags.

### [MEDIUM] The re-exec lock hold no longer follows the probe grace

**Location:** `internal/dobbyengine/loop_test.go#loopLockHoldTime`

**Issue:** Turning `<-time.After(d)` into `time.Sleep(d)` brought the hold under the tier0 rule against a sleep of a second or more (`pattern/PATTERN-test-speed.md:142`).
Commit 5820909 therefore cut the hold from `lock.ProbeGrace+time.Second` (1.25 s) to a literal `600 * time.Millisecond`.
The helper's name and comment still promise a hold "past the probe grace", but nothing ties the value to `lock.ProbeGrace` (250 ms, `internal/lock/lock.go:16`).
Two subtests tell a re-exec's wait (`ReexecLockWait`) from a fresh start's probe-grace wait: "a re-exec takes a lock released after the probe grace and owes nothing" and "a record with this pid and no ticks reads as a re-exec…".
Each now passes even when the lock frees inside the grace, which happens on a loaded machine with only 350 ms of margin, or if `ProbeGrace` grows to 600 ms or more.
The tests would then stop checking what their names say without failing.

### [LOW] The test-speed background omits the execkit forms the scans now take

**Location:** `pattern/PATTERN-test-speed.md:123`

**Issue:** `cmd/lym/tierpurity_test.go` now bars `execkit.Command` and `execkit.CommandContext` from tier0 files, but the background's bar at line 123 names only `exec.Command` and `CommandContext`.
`internal/testcover/spawnscan.go` now treats an execkit command of `go` as out of process, but the list at line 413 names only `exec.Command("go", ...)`.

### [LOW] The execkit rule is stated with no exception for internal/proc

**Location:** `internal/testkit/doc.go:11`

**Issue:** `internal/testkit/doc.go` and the new bullet at `pattern/PATTERN-test-speed.md:342` both say a test builds every non-git command it starts through execkit.
The in-package tests of `internal/proc`, which the Goal names among the main packages, keep raw `exec.Command`: `proc_linux_test.go`, `tied_linux_test.go`, `envmarker_linux_test.go`, `procgroup_linux_test.go` and others.
They have to, because `costkit/kernel_linux.go:20` imports `internal/proc` and execkit imports costkit.
The change description states the cycle, but the rule text a reader acts on does not, so it reads as broken in the package the Goal names first.

### [LOW] The PATTERN.md entry rewording reaches past the change

**Location:** `PATTERN.md:77`

**Issue:** At the merge base the entry reads "which tests to write per the shipped test-economy rules".
Commits dfefdd2 and 5820909 trimmed it to "tests per the test-economy rules" to make room for the new kit clause under the file's length cap.
That clause is untouched by the Goal, and the trim drops what it bound: the choice of which tests to write and the shipped stencil.
No declared change or `Pattern-Departure:` trailer covers it.

### [NIT] The Windows branch double-counts one process

**Location:** `internal/orchcli/moveaccount_integration_test.go:37`

**Issue:** The test builds `execkit.Command("cat")` and, on Windows, replaces it with `execkit.Command("cmd", "/c", "more")`.
Each build counts a process, so a Windows run counts two for the one it starts.

## Rejected

- shuttlecli `finishDone` now sees `run.Wait`'s result up to a second late: its timeout, its interval and its failure messages are unchanged, so it is slower only and loses no check.
- No scan keeps new test code on execkit and pollkit: the Goal asks for the kits and the switch, not a guard, so asking for one would widen the scope.
- The polls left on timers (`beamcli/dobbyreexec_unix_integration_test.go:111`, `gitexec/export_test.go:94,141`, quiet windows such as `loomcli/landlocally_integration_test.go:318` and `seatengine/engine_test.go:640`, and deadline timers in a `select`) fit the exceptions that `costkit`'s doc and the change description state. None is a poll on a condition that the Goal moves.
- Ratchet baselines: `_bolt/.lym/gate/package-baselines.json` holds a stated rise with a reason under this task's slug for each converted package. They were raised through `lym gate baseline raise`, the step the ratchet provides, not through a loosened margin.
