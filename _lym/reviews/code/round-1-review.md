---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: lymnet/peerengine/windowshost.go#farmGamingFunctions
    summary: "Update-Playing retries a report that did not get through every 5 seconds, spawning wsl.exe each time with no backoff, which breaks the Backoff rule of PATTERN-daemon-wakeups and the sentence the diff adds there"
    fix: "In the PowerShell function Update-Playing inside the constant farmGamingFunctions, move the line `$gaming.told=$gaming.program` from after the Send-Playing line to directly above `if(-not (Test-Running)){return}`, so told holds the program last tried. A failed or skipped report is then tried again at the next minutely pass, which always reports. Keep the closing `}}` of the function on its last line, and keep the Test-Running line directly followed by the `$gaming.settings=Send-Playing $gaming.program` line, since lymnet/peerengine/peerengine_test.go asserts those two together. Extend the comment line on Update-Playing to say that a report that fails is tried again at the next minute. The sentence in pattern/PATTERN-daemon-wakeups.md then holds and stays as it is."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: lymnet/farmserve/peerservice.go#RunPeerService
    summary: "While a listed program runs, ReportGaming rewrites the peer record each minute, and RunPeerService takes each write for an operator's change: it resets the server keeper's backoff and starts a dial round to every unlinked peer"
    fix: "In RunPeerService, have an event whose only effect on the record is a changed GamingOn still wake the sync, but call neither Discovery.Kick nor keeper.retry. Read the record with peerengine.ReadRecord(service.Dirs) before the loop and at each event. Skip the two calls only when both reads succeeded, GamingOn differs between the two records, and the records are equal by reflect.DeepEqual once GamingOn is set to nil in both. A write that changes nothing must still kick and retry, because `lym peer start` relies on it: peerengine.Start writes the record through records.UpdateJSON, which writes also when the content is the same. Put the comparison in a small named function, and say in RunPeerService's comment that a new gaming report alone does not have discovery look again. No new test is needed."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/peercli/gaming.go#runGaming
    summary: "`lym peer gaming` accepts a change on a WSL machine with no farm role, where no script keeps gaming mode, although its help, doc.go and refusal text say it refuses there"
    fix: "In runGaming, add `|| !record.Farms()` to the condition that refuses a change; peerengine.Record.Farms is exported and reports whether the machine runs tier runs for any sender. The present way forward, `lym peer slots`, does not help a machine with no farm role, so give that case its own way forward: run `lym peer join --farm-for all` on this machine from a shell outside any lym session. In the gaming subtest of TestPeerVerbs in internal/peercli/cli_test.go, extend the existing refusal check with a WSL machine made by newUnjoinedHarness, which has no farm role. The subtest's machine septim comes from newHarness, which joins with FarmFor All, so its later calls still pass."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: cmd/lym/farmwatch.go#farmWatchCommand
    summary: "With no farm server running and an unreadable peer record, the view now says the farm's state cannot be read and drops the line on the missing step, although the status itself was read"
    fix: "In farmWatchCommand, read the policy and set status.Gaming only when status.Serving is true, and join policyErr into the error passed to farmserve.WatchLines only then. WatchLines shows the gaming line only while the farm runs, so nothing else is lost, and a stopped farm again shows `missing`, which already names a record that cannot be read."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: docs/gate-farm.md:153
    summary: "A CPU number the machine lacks is accepted by --cpus, and the script then sets no preference while the verb and the farm window say gaming mode is on; only farm.log names the cause, and no text says so"
    fix: "The distribution may see fewer CPUs than Windows, so the verb cannot check the number itself. State the outcome instead. In the `--cpus` bullet of `Gaming mode on a WSL farm` in docs/gate-farm.md, add that a list naming a CPU the machine does not have sets no preference at all, and that the script then writes the cause to `%ProgramData%\\lymfarm\\farm.log`. Say the same in one sentence of the gaming verb's Long text in internal/peercli/cli.go."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:521
    summary: "Three descriptions of what `lym farm watch` shows leave out the new gaming line: docs/gate-farm.md, docs/overview.md and the mode's paragraph in RunMode's comment"
    fix: "Add that the view names the program that has gaming mode on: in the opening paragraph of `Watching what a machine runs for its peers` in docs/gate-farm.md, in the cmd/lym/farm.go row of docs/overview.md (line 298), and in the `lym farm watch` paragraph of RunMode's comment in lymnet/farmserve/modes.go."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/peerengine/block.go#Leave
    summary: "Leave's comment lists what stays in the record after a leave, and the gaming settings, which now stay too, are missing from it"
    fix: "In Leave's doc comment, extend the sentence `Blocks, kept-off rows, the pool, the mode and the SSH port stay` with the RAM root size and the gaming settings, both of which the function leaves in the record."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: lymnet/peerengine/windowshost.go#farmGamingFunctions
    summary: "The comment says Update-Preference's first call clears a preference an earlier feed left, which is untrue when the settings name no CPUs by then"
    fix: "In the comment on farmGamingFunctions, change `Its first call clears one that an earlier run of the feed may have left.` to say that it does so only while the settings name CPUs. Leave the code as it is: clearing with no CPUs set would touch a preference this script did not set, which an empty list must not do."
---

The change does what the board entry asks: the three settings, the detection, the CPU preference, the lowered slots and the line in the farm window are all there.
One constraint is broken, and it takes a one-line move to mend.
The `tier0` tests of `internal/peercli`, `lymnet/peerengine`, `lymnet/farmserve` and `internal/viewcli` pass, with 540 passed, none failed and 32 skipped.
The PowerShell and C# code was judged by reading alone, since no Windows host was available to this review.

### [BLOCKING] A report that fails is retried every 5 seconds with no backoff

**Location:** `lymnet/peerengine/windowshost.go`, `Update-Playing` in `farmGamingFunctions`

**Issue:** `$gaming.told` is set only after `Send-Playing` succeeds.
When a listed program starts or ends and the report does not get through, `program` stays different from `told`.
Each 5-second pass then runs `wsl.exe --list`, and also `wsl.exe ... farm gaming` while the distribution runs, for as long as the failure lasts.
`pattern/PATTERN-daemon-wakeups.md` asks that a wake that spawns a process doubles its wait while nothing changes.
The diff's own sentence there, "which spawns nothing until the listed program that runs changes", is untrue in this state.
The practical cost is small, and the severity follows from the rule that a violated constraint blocks.

### [MEDIUM] The minutely report resets the peer service's backoff

**Location:** `lymnet/farmserve/peerservice.go`, the event case of `RunPeerService`

**Issue:** Each report that gaming mode is on writes a new `Until` into the peer record.
`RunPeerService` watches that file and calls `Discovery.Kick()` and `keeper.retry()` at each event.
`retry` clears the keeper's `failures` and `next`, so a farm server that fails to start is tried and warned about every minute instead of backing off to 15 minutes.
The kick also starts a dial round to every peer with no open link, SSH destinations included.
Both happen while someone plays, which is when the farm should do less.

### [MEDIUM] The verb accepts a change on a WSL machine that is no farm

**Location:** `internal/peercli/gaming.go`, `runGaming`

**Issue:** The refusal checks only for WSL and own-user mode.
A joined WSL machine that only sends runs has `feed.ps1`, which holds no gaming functions.
With a current script it gets exit 0 and no note, and the setting never acts.
The help says that a change refuses "on a machine that is no WSL farm with a farm user".

### [LOW] An unreadable peer record is shown as an unreadable farm state

**Location:** `cmd/lym/farmwatch.go`, `farmWatchCommand`

**Issue:** `policyErr` is joined into the error `WatchLines` takes for a status record that was not read.
With no server running, the first line then says "The farm's state cannot be read." and the line on the missing step is dropped.
Before the change the view said that the farm is not running and why the step could not be read.

### [LOW] A CPU the machine lacks fails out of sight

**Location:** `docs/gate-farm.md`, the `--cpus` bullet

**Issue:** `--cpus 900` is stored with exit 0.
On the host `CpuPreference.Set` refuses the whole list, so no preference is set.
The verb still shows the program as `running`, and the farm window says that gaming mode is on.
One line in `farm.log` is the only trace, and neither the help nor the docs say to look there.

### [LOW] Other descriptions of the farm view omit the gaming line

**Location:** `docs/gate-farm.md:521`, `docs/overview.md:298`, `lymnet/farmserve/modes.go` (`RunMode`)

**Issue:** Each lists what `lym farm watch` shows, and none names the new line.

### [LOW] The comment on `Leave` misses the gaming settings

**Location:** `lymnet/peerengine/block.go`, `Leave`

**Issue:** The comment lists what a leave keeps in the record.
The gaming settings now stay too, and the RAM root size was missing already.

### [NIT] The comment on the first clearing claims too much

**Location:** `lymnet/peerengine/windowshost.go`, the comment on `farmGamingFunctions`

**Issue:** A feed that `Stop-Feeder` kills leaves its preference in place.
The next feed clears it only when `settings.cpus.Count` is above 0.
When the operator emptied the CPUs or the list just before the feed was replaced, the old preference stays until WSL stops.
The case is narrow, so only the comment needs a change.

## Focus entries settled

- **Pool resize:** not a defect.
  `reportQueue` rereads the policy for each connection, on a change of the policy file and on a timer of at most a minute, and `admit` resizes the pool there.
  Queued runs so get the slots back with no new lease or Hello, also when a report expires.
  A pool below the held slots leaves granted runs alone and clips the queued requests.
- **CPU preference:** correct for a failed set, a list emptied while on and a closed window.
  A restarted WSL ends the farm window, and the next start runs a new feed.
  The one gap is F8.
- **Feed loop:** the minutely report keeps the three-minute report alive.
  Windows PowerShell drops the empty argument, and the mode accepts a call without one.
  A stopped distribution is never started.
  A failing call is F1.
- **Script size:** each of the three parts is about 4,300 characters, and `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` holds every line to 8191.
- **`lym farm gaming`:** the operator's user owns the record and writes the policy, as the peer verbs do.
  The minutely write is F2.
- **Check first:** the change description claims that setting and clearing on `vmmemWSL` both succeeded as administrator, with figures.
  The declarations match the Windows structures: the offsets 8, 12 and 14, the access right `0x2000`, and group times 64 plus index as the CPU number.
- **The verb:** the strand refusal and the note on an older Windows script are right.
  The missing refusal is F3.

## Rejected

- `Send-Playing` has no time bound on `wsl.exe` (lens code-correctness, 4): `Test-Running` and `Get-Address` in the same loop were already unbounded, so a hung `wsl.exe` stopped the feed before this change too.
- The fixed 5-second look does not back off (handler): the board entry asks for a look every few seconds, and a look that finds no change spawns no process.
- A restarted feed first reports that no program runs, so the slots return for up to 5 seconds (handler): it lasts one look and follows only from the operator starting the farm anew.
- The evidence for `Check first` stands in the change description and in no commit (lens code-scope, noted and not raised): the board entry asks for the check, not for a place to record it.
