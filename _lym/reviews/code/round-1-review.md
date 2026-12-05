---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/slackcli/wiring.go:180
    summary: The product-fault fix lands in slackcli, creelcli and creelengine, while the added entry "Landlock only in a child process" says fixes stay within internal/areaengine and internal/areacli; no trailer or added entry licenses the departure, and the change description does not name it.
    fix: "Leave the code in place and defer this finding to the run's parent. A revert is no sound fix: the fault is in the in-area `lym slack start` and `lym slack away` verbs, and the supervisor in areaengine runs outside the area, where `hubgeom.RefuseSpawnOutsideArea` (internal/creelcli/spawn.go) refuses the daemon spawn. The parent rules whether the entry's package limit covers this fix; a ruling the record can no longer take goes to a board note."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/slackcli/wiring.go#startCreelForAreaRelay
    summary: The amended board entry asks the run to fix the faults its runs show, and commit 2f68a6f28 fixes one, but no commit of the range carries a `Root-Cause:` trailer naming the defect the fix removes.
    fix: "Give the fixer's commit of this round a `Root-Cause:` trailer naming the defect, not its symptom: an in-area `lym slack start` or `lym slack away` asked the area's supervisor for the relay without starting the hub's creel daemon, which no process outside the area, the relay included, may start. The trailer goes on a new commit; never rewrite 2f68a6f28."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/slackcli/wiring.go:164
    summary: The daemon start runs before EnsureRelay's own judgement, so inside an area `lym slack away` with no orch's button on now spawns a creel daemon it does not need and fails outright when that daemon cannot come up, where its Long text says it sets the presence without a relay.
    fix: "In the `c.ensure` closure at internal/slackcli/wiring.go:164, call `startCreelForAreaRelay` only when some orch of the hub has its slack button on, read through `slackengine.ReadForwarding(geom.ForwardingPath)` as `forwardingOff` in internal/slackcli/toggle.go reads it; with no button on, go straight to `slackengine.EnsureRelay`. Unverified: the exact shape of ReadForwarding's result, which the fixer reads before writing the check."
  - id: F4
    severity: LOW
    class: decision
    origin: lens:code-affected-set
    location: internal/slackcli/wiring.go:164
    summary: Only relay starts that pass through slackcli's `c.ensure` start the daemon first; inside an area, orch start's relayStarter (internal/orchcli/start.go:652), the anchor change's StartRelay (internal/fabriccli/anchordeps.go:287) and the dobby tick's EnsureRelayWhileAway (internal/beamcli/dobbydeps.go:1276) still ask the supervisor for a relay with the daemon possibly down, and that relay's first read waits until some other in-area creel call starts it.
    fix: "Two choices for the author. Either accept the gap and say in the change description that these paths recover once any in-area creel call starts the daemon, since `firstRead` in internal/slackengine/relay.go retries every refusal but a strand-pane one; or give each of the three callers the same daemon start, calling `creelcli.StartHubDaemon` when `areaengine.HostProc().Self()` answers inside, which also widens the departure F1 names."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/creelengine/client.go:144
    summary: The doc comments of `Client.Reach` and `creelcli.StartHubDaemon` say the daemon is made to answer, but Reach only completes a connect on the socket path and reads no response, so the hub check a call makes on the response's hub path never runs.
    fix: "Reword the doc comment of `Reach` at internal/creelengine/client.go:144 to say it returns once the hub's socket accepts a connection, and the first line of `StartHubDaemon` at internal/creelcli/goclient.go:68 to say it makes the hub's daemon socket accept a connection, starting the daemon when none does; neither claims that the daemon answered."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:16
    summary: The change description counts 27 TestArea subtests twice, but TestArea (internal/areacli/area_test.go:475) runs 26 named subtests and no generated ones.
    fix: "In _lym/landing/summary.md lines 16 and 17, drop the count of subtests and state the outcome alone, such as: before this change 11 subtests failed and the run took 258 s; after it every subtest passes in 24 s, none skipped. Unverified: the before figure of 11, which only the run that produced it shows."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/areacli/area_test.go:801
    summary: The gate command written from a pane lost the single quotes that wrapped the script path in `sh '<stem>.sh'`, so a rig base path holding a space would split the command.
    fix: "At internal/areacli/area_test.go:801-802, quote the script path inside the YAML command with escaped double quotes, as in `command: \"sh \\\"<stem>.sh\\\"\"` built from `stem`, since the whole `--set` value already sits inside shell single quotes."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/slackcli/doc.go:55
    summary: The package doc names `start` and `away` as the verbs that start the daemon inside an area, but switching an orch's slack button on (`forwardingOn`, internal/slackcli/toggle.go:219) does too, through the same `c.ensure`.
    fix: "At internal/slackcli/doc.go:55, name every verb that starts the relay through the shared seam: inside an area `start`, `away` and switching a slack button on start the daemon before they ask the supervisor for the relay."
  - id: F9
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: internal/areacli/area_test.go:950
    summary: The credential-helper line drops the space after `=` (`helper = \"` to `helper =\"`), an edit no decision asks for and the needed `gitIdentity +` prefix does not require.
    fix: "At internal/areacli/area_test.go:950, restore `helper = \"` with the space, keeping the `gitIdentity +` prefix."
---

### [MEDIUM] The product fix lies outside the packages the added entry names

**Location:** `internal/slackcli/wiring.go:180`, with `internal/creelcli/goclient.go:68` and `internal/creelengine/client.go:144`

**Issue:** The entry "Landlock only in a child process" says fixes stay within the Stage 1 area code in `internal/areaengine` and `internal/areacli`.
The diff's one product fix starts the creel daemon from the in-area Slack verbs, in three packages outside that set.
The fix is sound and the only place it can live, since the supervisor runs outside the area and the daemon spawn refuses any process outside it; the ruling on the limit is the parent's.

### [MEDIUM] No `Root-Cause:` trailer on the bug fix

**Location:** `internal/slackcli/wiring.go#startCreelForAreaRelay`

**Issue:** The board entry asks the run to fix every fault its runs show.
Commit `2f68a6f28` fixes the in-area relay's missing daemon, but neither it nor any other commit of `8564908b9..HEAD` carries a `Root-Cause:` trailer, which the rubric requires of a bug fix under a decision record.

### [LOW] The daemon starts even when no relay will

**Location:** `internal/slackcli/wiring.go:164`

**Issue:** `c.ensure` starts the daemon before `EnsureRelay` judges whether any button is on.
`away` calls it with no button check of its own (`internal/slackcli/cli.go:664`), so inside an area it now needs a working daemon to set the presence when no relay is wanted.

### [LOW] Other in-area relay starts skip the daemon start

**Location:** `internal/slackcli/wiring.go:164`

**Issue:** The orch's start, the anchor change and the dobby's tick each call `slackengine.EnsureRelay` or `EnsureRelayWhileAway` directly.
Inside an area they ask the supervisor for a relay with no daemon start, so that relay waits on its first read until another in-area creel call starts the daemon.
Closing the gap widens the departure F1 names, so the author chooses.

### [LOW] `Reach` and `StartHubDaemon` claim an answer they do not read

**Location:** `internal/creelengine/client.go:144`

**Issue:** `Reach` closes the connection `connect` returns and reads nothing.
The daemon sees EOF and writes a refusal to a closed connection, so the empty claim is never judged, which is harmless.
The doc comments' "answer" overstates that.

### [LOW] The change description's subtest count is off by one

**Location:** `_lym/landing/summary.md:16`

**Issue:** `TestArea` has 26 `t.Run` subtests with literal names and none built in a loop; the description says 27 on two lines.

### [NIT] Unquoted script path in the pane's gate config

**Location:** `internal/areacli/area_test.go:801`

**Issue:** The old command quoted the script path; the new one cannot use single quotes inside the shell-quoted `--set` value, and dropped the quoting.

### [NIT] The package doc names an incomplete set of verbs

**Location:** `internal/slackcli/doc.go:55`

**Issue:** The slack button's switch-on also runs through `c.ensure` and starts the daemon, which the doc leaves out.

### [NIT] Unrequested whitespace change in the credential helper

**Location:** `internal/areacli/area_test.go:950`

**Issue:** The space after `helper =` was dropped; git reads both forms, so the change does nothing the task asks for.

## Holistic notes

- The away subtest pins the daemon-down case deterministically: `storeSlackLogin` stops and starts the area before `slack away`, and `AHubRunningOutsideItsAreaNeedsAStop` asserts that a stop ends the creel daemon and a start leaves no socket.
- No check is loosened: the refused bind moved to a new socket beside the supervisor socket, while the refused unlink still guards the socket itself; the creel directory's write probe became a granted bind and a refused regular file, which is tighter.
  `creel log` in place of `creel hubs`, the gate config from a pane and the git identity keep each subtest checking what its name states.
- `processInsideArea` in `c.ensure` adds no new failure mode outside an area: `EnsureRelay` already reads the same `Self()`, which answers outside on every platform but Linux.
- Every test that skips below ABI 9 lives in `internal/areacli`; `TestAreaEngineSessions` now skips for unset login variables, not the kernel, as the description says.
- The door `two-way` and the blast radius `slack` hold: the diff changes no record format and no config meaning, and its new code runs only from the Slack verbs.

## Rejected

- Commit `2f68a6f28` says the relay's first read was "refused for good" while `firstRead` retries: the change description already gives the accurate account, and a commit message is no fixer work without rewriting history.
- The research index and preamble naming the task slug `area-abi9-proof`: the index cites task slugs as its own convention throughout, such as `area-creel-identity`.
