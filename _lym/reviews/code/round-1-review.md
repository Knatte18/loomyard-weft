---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: cmd/lym/farm.go:26
    summary: "`lym farm` with no mode word now panics with an index out of range instead of printing the refusal that lists the modes"
    fix: "In `runFarm`, check the length before reading `args[0]`: `window := len(args) == 2 && args[1] == peerengine.FarmWindowFlag`, then `if (len(args) == 1 || window) && args[0] == peerengine.FarmWatchMode {`. An empty list then reaches `farmserve.RunMode`, whose default case prints the refusal and returns 2. In the doc comment, change \"whose first element is the mode word\" to say that args may be empty, which gets the refusal of an unknown mode. Add no test."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description calls the door two-way, but a revert does not undo the change on a farm machine that ran the new Windows script"
    fix: "In `_lym/landing/summary.md`, section `## Merge danger`, change the `**Door:**` line to `**Door:** one-way`, that word alone. Leave `**Blast radius:** farm`. In the bullet on `WindowsSetupRevision` under `## Design decisions`, add that a revert leaves a machine that ran the new script with the new logon task and window, and that `lym peer start` then does not name the Windows script as lacking, since the recorded revision 3 is not below 2."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md:137
    summary: "The rule document's list of what the peers directory holds lacks the new farm window script"
    fix: "In `pattern/PATTERN-lym-files.md`, after the two lines on `netdirs.WindowsSetupScriptName` in the peers directory bullet, add at the same indentation: \"It holds there the farm window's script `netdirs.FarmWindowScriptName` too,\" and on the next line \"which the window the logon task opens runs as the operator's user.\""
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/peerruns.go:164
    summary: "The window says the farm starts at the next run a linked machine sends, which is false until the peer setup script has run"
    fix: "In `WatchLines`, change the line to \"Once this machine's setup steps have run, it starts when a linked machine next sends it a run.\" Change the same literal in `want` of `TestTheFarmWindowSaysWhetherTheFarmRunsWhenItsServerIsGoneOrItsRecordIsBroken` in `lymnet/farmserve/peerruns_test.go`. Unverified: that the changed test still fails once the line is dropped; it compares the whole list of lines, so it should."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:306
    summary: "The doc says a farm without the status directory shows nothing, but the view now states that the farm is not running, even while a server runs"
    fix: "In `docs/gate-farm.md`, section Watching what a machine runs for its peers, replace the sentence \"A farm whose peer setup script ran before that directory was one of its steps shows nothing until the script runs again.\" with \"On a farm whose peer setup script ran before that directory was one of its steps, the server writes no record,\" and on the next line \"so the view says that the farm is not running, also while it runs, until the script runs again.\""
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/dirs.go:489
    summary: "Three comments still describe the status record or the watch view as runs only, one of them the twin of a comment the diff corrected"
    fix: "In `internal/lymdirs/dirs.go`, change the second line of the `FarmStatusRecordName` comment to \"It names each connected peer and each run the farm server runs for a peer, and the server rewrites it at every change.\", as `lymnet/netdirs/farmnames.go` now has it. In `cmd/lym/farmwatch.go` line 1, say that the view shows whether this machine's farm runs, which peers are connected and what it runs for them. In `lymnet/peerengine/sshwords.go`, say the same in the first line of the `FarmWatchMode` comment. Leave the other places that call it the record of the runs for peers."
---

The change does what the entry asks.
One window opens at logon, holds WSL through a shell loop that survives a failing watch, and states the farm's state and the cost of closing it.
A machine set up before is told to run the Windows script again.
No finding blocks.
Nothing of the Windows script was run in this review: this machine has no Windows, so those verdicts rest on reading.

### [MEDIUM] `lym farm` with no mode word panics

**Location:** `cmd/lym/farm.go:26`

**Issue:** `ModeArgs` returns an empty list and true for a bare `lym farm` (`lymnet/farmserve/modes.go:103-104`), and `main` hands it to `runFarm`.
The old condition tested `len(args) == 1` first; the new one reads `args[0]` first.
I ran `go run ./cmd/lym farm` on this tree: it ends with `panic: runtime error: index out of range [0] with length 0` at `farm.go:26`.
`lym farm bogus` still prints the refusal that lists the modes, which is what the bare form printed before.

### [MEDIUM] The merge-danger door is called two-way

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The final-summary spec calls a door one-way when a revert of the landing commit does not undo the change's effect.
Once the new Windows script has run on a farm machine, that machine holds a rewritten logon task and a record at revision 3.
After a revert the constant is 2 again, and `staleSetupReason` (`lymnet/peerengine/start.go:208`) counts only a lower recorded revision as stale, so `lym peer start` does not name the script as lacking.
The logon task goes on opening the new window, whose script runs `lym farm watch -window`, which the reverted `lym` refuses with exit 2.
The window then holds WSL but shows that refusal at each try.

### [MEDIUM] PATTERN-lym-files does not place the new script

**Location:** `pattern/PATTERN-lym-files.md:137`

**Issue:** The machine-wide state section lists what the peers directory holds, the peer setup script and the Windows script among them.
The diff adds a third script there (`lymnet/netdirs/netdirs.go:87-89`, written at `lymnet/peerengine/setup.go:107`) and leaves the list as it was.
The placement itself follows the rule, so this is a gap in the document and no violation.

### [LOW] The window promises a start that cannot happen yet

**Location:** `lymnet/farmserve/peerruns.go:164`

**Issue:** Step 6 of the Windows script opens the window, and only step 10 prints the peer setup script to run.
Until that script has run, the farm machine refuses the login that starts the server, as `docs/gate-farm.md` says.
On a new machine the window so says "It starts when a linked machine next sends it a run." while no run can start it.

### [LOW] The doc's caveat on a missing status directory no longer matches the view

**Location:** `docs/gate-farm.md:306`

**Issue:** `ReadPeerStatus` skips a missing record without an error, and `WatchLines` then says "The farm is not running: no farm server runs on this machine."
On a farm that lacks the status directory the server only logs its failed write, so the view states this while the server runs.
The doc says that such a farm "shows nothing".
`lym peer start` names the peer setup script when its revision lags, so a corrected sentence is enough and the code can stay.

### [LOW] Comments that still describe runs alone

**Location:** `internal/lymdirs/dirs.go:489`

**Issue:** The diff corrected the comment of `netdirs.FarmStatusRecordName`, and the same sentence stands uncorrected on its twin in `lymdirs`.
The file comment of `cmd/lym/farmwatch.go` and the comment of `FarmWatchMode` in `lymnet/peerengine/sshwords.go` also describe the view as showing runs only.

## Focus verdicts

- **Logon command and step 8, quoting and patterns:** no defect.
  - The path stands in double quotes for `cmd` and has its single quotes doubled for PowerShell, and a double quote or line break in it is refused.
  - A `%NAME%` in the state directory's path would be expanded by `cmd`; no default path holds one.
  - The closing pattern matches the `cmd.exe`, `powershell.exe` and `wsl.exe` processes of both earlier windows.
    It does not match the new window, and step 8 leaves out its own process.
- **The title as proof of a hold:** it holds well enough.
  `cmd /c` ends when `wsl.exe` or `sh` fails, so its process is gone by step 8, which runs after the address, port and hibernation steps.
  Step 8 then fails, the earlier windows stay, and no record is written.
- **The shell loop:** no defect.
  It goes on after exit 0, a failure, a signal to the watch, and Ctrl-C during the watch or a sleep.
  A replaced `lym` is re-executed with the same arguments, so `-window` stays.
- **The status record:** correct for several connections of one peer, a connection that fails early, a record without the field, and an unreadable record beside a live one.
  A failed write leaves the previous record until the next change, as before the diff.
  Two live servers of different builds are under Rejected.
- **Operator-facing sentences:** F4 and F5.
- **Scope:** every goal point is built, and no change lacks a reason.
  `WriteRootSteps` writes the window script wherever it writes the Windows script.
  No removed name is still referenced.
- **`watch` dispatch:** F1; every other argument list is handled.
- **Commit trailers and tests:** both removed checks have a `Loosened-Check` line with a cause, and the `Root-Cause` line names the defect the diff removes.
  The renamed tests check what their names say.
  The shell-script test ends its script by a kill at the sixth wait, with a one-minute deadline behind it, and leaves nothing running.

## Rejected

- Two live servers, one of an earlier build without `connected` and one with an empty list, read as "No machine is connected." (lens code-correctness, NIT): it needs both serving modes live at once on different builds, and it ends with the older server's update.
- Say that the state is unknown when the farm-user status directory is missing (lens code-correctness, LOW): that directory is also missing on every own-user machine, and the old text made the same claim; F5 corrects the doc instead.
- `HomeStateSubdir` and `LymDirName` in `internal/standalonestate` lost their only outside user (lens code-affected-set, NIT): both are still used in their package, so nothing is dead, and narrowing them is no part of this change.
- The remaining places that call `peer-runs.json` the record of the runs for peers (part of the lens code-affected-set finding behind F6): they name the record or its directory and do not list its content.
