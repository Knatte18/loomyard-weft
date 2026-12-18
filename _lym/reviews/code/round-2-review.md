---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "Passes no longer rewrite the gate's slug, but no gate is installed in the dobby at all. The dobby starts in the hub root (dobbyengine/start.go:322), which is no git repository, so tendercli.InstallNetworkGate's lymcwd.Resolve fails and returns before pauserecord.InstallGate. No pause holds an in-process pass's network calls, and none is marked in flight."
  - id: F2
    status: resolved
    answer: The bootstrap child now runs under the pass's context with a WaitDelay, so the cancel watch ends it. The route it takes breaks PATTERN-child-processes, raised as F14.
  - id: F3
    status: resolved
    answer: driverStep reads the cancel lock when a step fails and ends the pass's context. goDriver.run returns ctx.Err() after Step before any hand-back. TestBattenDriverDeps and the new TestGoDriver_Settle row pin both.
  - id: F4
    status: open
    answer: Held by the parent, and the record lists no added entry that settles it.
  - id: F5
    status: resolved
    answer: inProcessPassOf counts an in-process batten record of a dobby pid, and the dobbyPassInFlight doc comment names the window before registration, as the fix allowed.
  - id: F6
    status: open
    answer: Held by the parent, and the record lists no added entry that settles it.
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: open
    answer: "Partly fixed. The fixer's reason for skipping the CheckBinary assertion does not hold: leftover_test.go's row \"a teardown in flight holds the binary check\" drives the loop through newLoopHarness with a checkBinary fake. RunPassInProcess's panic path is still untested, and the change description does not name it."
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/battencli/wire.go:956
    summary: "No pause holds an in-process pass's network git and GitHub calls, and none of them is marked in flight. The dobby process has no pause gate: it runs in the hub root, so InstallNetworkGate returns before installing one. A hub-wide pause, a run's pause and an adopt's Bolt hold therefore no longer hold a running pass. A pass in its own process was held. The setGateSlug comment (inprocess.go:73) and the change description's Open risks say the passes share the dobby's gate, and that gate does not exist."
    fix: "Install a pause gate that the network calls of a dobby's in-process passes go through. (a) Preferred, as round 1 asked: carry the pass's slug on its context and have pauserecord.Network and Admit read it before the installed gate's Geometry.Slug, through the gitexec, githubclient, gitrepo and fabricengine callers. (b) Minimum: in internal/beamcli/cli.go runDobbyWith, once placeDobby has resolved prime, call tendercli.InstallNetworkGate(lymcwd.WithCwd(ctx, prime.WorktreePath()), &hubSlug, tendercli.DetachedChild{}, true) with hubSlug set to \"\". beamcli already imports tendercli. That makes a hub-wide pause and the prime's pause hold the passes and mark their calls, though a run's own slug pause still does not. With either option, rewrite the setGateSlug doc comment in internal/battencli/inprocess.go and the Open risks bullet of _lym/landing/summary.md to state what holds a pass. Under (b), name the gap that a slug pause leaves. Unverified: that lymcwd.ResolveWorktree accepts prime.WorktreePath() on a subpath-anchored hub. Also unverified: whether a gate on the dobby's own loop holds a dobby step that must run during a pause, such as the catch-up or the hibernate request. The dobby carries clihelp.RunProcessAnnotation, so it was meant to be held, but no gate was ever installed for it."
  - id: F4
    carries: F4
    severity: MEDIUM
    class: decision
    location: internal/battencli/inprocess.go:47
    summary: "RunPassInProcess recovers a panic only on the pass's own goroutine, so a panic in a goroutine the pass starts still ends the dobby and every other run. Two more facts bear on the parent's ruling. A recovered panic leaves every file lock the pass held without a defer held by the long-lived dobby. One example is the board write lock fabricengine.Bolt.runPull takes inside runRule (bolt.go:411-426), which it releases only on the paths that return. A process exit used to free such a lock, so a panic now blocks every run. Also, the dobby gives a panicking run another pass on the next probe tick, so a run that panics every time is retried and not halted."
    fix: "Parent's choice. (a) Build the containment: add a deferred recover to every goroutine the batten and shed pass path starts, starting with stopOnCancel's watcher in internal/battencli/inprocess.go. After a recovered pass panic, have the dobby halt that run, for example with a park the probe tick does not re-pass, and re-exec once no other pass is in flight, so the locks the panicked pass held are freed. (b) Rule that the goal's containment covers the pass's own goroutine only, and record in the change description's Open risks that a recovered panic can leave hub locks held until the dobby restarts, and that a panicking run is retried on each probe tick."
  - id: F6
    carries: F6
    severity: MEDIUM
    class: decision
    location: internal/dobbyengine/loop.go:656
    summary: Once a replaced binary is seen, no pass of any run starts until every pass in flight has ended, and a pass can run for hours. One lym install therefore stalls every other run's passes for that long.
    fix: "Parent's choice. (a) Accept the stall as the price of an in-process re-exec, and state it in the change description's Open risks and in the dobbyengine doc. (b) Bound the hold, for example by letting passes start again once the hold has stood past a set time, and re-exec only at a moment with no flight."
  - id: F9
    carries: F9
    severity: MEDIUM
    class: scope
    location: internal/battencli/inprocess.go:47
    summary: "Two behaviours that guard the dobby still have no test. One is RunPassInProcess turning a panic into exit 2 and removing its in-process record. The other is the loop's binary check waiting while a pass is in flight (loop.go:820, len(d.flights) == 0). The change description does not name either gap."
    fix: "Add a subtest to the table in internal/dobbyengine/leftover_test.go beside \"a teardown in flight holds the binary check\", or to loop_test.go, named for a pass in flight holding the binary check. Use newLoopHarness. Set h.deps.Runs to a drivable run and h.deps.SpawnPass to return a channel that never delivers. Count h.checkBinary calls, and assert none. For RunPassInProcess, either build a hubforge-backed test that drives the pass to a panic, or add to the Check by hand section of _lym/landing/summary.md that the panic-to-exit-2 path and its record removal are not covered by a test. Unverified: that newLoopHarness's run lets a pass start before its last tick, and that a hubforge hub can drive `batten run` to a panic without a seam."
  - id: F14
    severity: BLOCKING
    class: design
    location: internal/battencli/wire.go:1480
    summary: "The bootstrap child now starts with exec.CommandContext on the pass's context, so a cancel ends that run's process with os.Process.Kill, outside runproc. PATTERN-child-processes says a run's processes are ended or signalled only through runproc, and a site that signals one by any other route is a review finding."
    fix: "In the Spawn seam in internal/battencli/wire.go, go back to exec.Command and remove cmd.WaitDelay. Call proc.Detach(cmd), then cmd.Start(). Register the child with runproc.Register(fabriclayout.RunProcDir(location.HubPath), slug, record), where record is runproc.ChildRecord(cmd.Process.Pid, role, cmd.Args). Then cmd.Wait() and runproc.Remove the same record. The cancel's End then ends the child through its own record, as the end_test.go row for an in-process host shows with pid 78. Add the internal/proc import to wire.go. Keep childSpawnError on the wait error and the captured output. Unverified: which runproc role fits a loom bootstrap child. When none does, add a role constant with its doc comment beside RoleCapture in internal/runproc/record.go. Also unverified: whether this seam runs in the in-process pass or in the step loop process. In the step loop process, the loop's group end reaches the child already, and the registration is still what the rule asks for."
---

### [BLOCKING] No pause gate holds an in-process pass's network calls

**Location:** internal/battencli/wire.go:956

**Issue:** Before this change a `lym batten run` process ran in the prime's anchor as a run command, so the lym root hook installed a pause gate. `battenCLI.wire` then set that gate's slug to the run's slug.
The dobby is started with `cmd.Dir = geom.HubRoot` (`internal/dobbyengine/start.go:322`).
The hub root of this hub is no git repository (`git -C /home/knatte/Code/loomyard-LYMHUB rev-parse` answers "not a git repository").
So `tendercli.InstallNetworkGate` fails at `lymcwd.Resolve` and returns before `pauserecord.InstallGate`.
`RunPassInProcess` runs only the batten subtree (`c.command()`), so the root hook never runs for the pass either.
`pauserecord.Network` and `Admit` then return at once with no wait and no in-flight marker (`hold.go`, "With no gate installed it returns zero and a no-op at once").
In-process passes therefore bypass every pause entry for their fetches, pushes and GitHub calls, an adopt's Bolt hold included (PATTERN-dobby-runs, Adopt hold), and `lym tender status` lists none of their operations in flight.
The batten pre-run's own covered check still refuses a pass that starts under a pause, but a pass already running is not held.
The change description says a pass shares the dobby's one network gate, and so does the new `setGateSlug` doc comment.
That gate does not exist.

### [MEDIUM] Panic containment covers only the pass's goroutine, and a recovered panic can keep hub locks held

**Location:** internal/battencli/inprocess.go:47

**Issue:** Carried from round 1 and still held by the parent.
Two facts read this round bear on the ruling.
A recovered panic unwinds the pass's stack, but a file lock taken without a defer stays held by the dobby's open descriptor.
For example, `Bolt.runPull` releases the board write lock only on the returning paths around `runRule`.
Before, the process exit freed such a lock; now the dobby lives on holding it.
`passExited` counts exit 2 as a failing pass, and `planPass` gives the run a pass again on a probe tick, so the run is retried and not halted.

### [MEDIUM] A replaced binary stalls every run until the longest pass ends

**Location:** internal/dobbyengine/loop.go:656

**Issue:** Carried from round 1 and still held by the parent; the code is unchanged in what the finding names.

### [MEDIUM] The pass's panic path and the binary check's flight condition are untested

**Location:** internal/battencli/inprocess.go:47

**Issue:** Round 2 added rows for DriveVerb's panic, the driver's ended context and the held exit.
It left the loop's `len(d.flights) == 0` condition on `CheckBinary` untested, on the grounds that the passes harness does not drive the loop.
`newLoopHarness`, which `leftover_test.go` already uses to assert that a teardown in flight holds the binary check, does drive it.
`RunPassInProcess`'s recovery to exit 2 with its record removed still has no test, and the change description names neither gap.

### [BLOCKING] The bootstrap child is ended outside runproc

**Location:** internal/battencli/wire.go:1480

**Issue:** The round-1 fix for F2 changed `exec.Command` to `exec.CommandContext(ctx, ...)`.
When the pass's context ends, Go kills the child with `os.Process.Kill`.
PATTERN-child-processes, under Run process owner, says a run's processes are ended or signalled only via runproc's end verbs, and that "A site that signals a run's process by any other route is a review finding."
The repository's rule outranks the other `CommandContext` site in `internal/shedverbs/loopchild.go`.
Registering the child gives the cancel's `End` a record to end it by, and `end.go` plans a registered child of an in-process host directly, as the new `end_test.go` row shows.

## Rejected

- `TestInProcessPassOf` tests the unexported `inProcessPassOf` through `export_test.go`, as `TestLiveUnsparedChild` beside it does. An incremental round raises no new non-BLOCKING finding, so it is not raised.
- The dobby's binary-replaced hold keeps a held run's exit in `heldExits`. After a successful re-exec the new process sets `owesAll`, so every run gets a pass on its first tick and the lost in-memory exit costs nothing.
- `driverStep` ends the pass's context synchronously when a step fails under a held cancel lock, and `goDriver.run` checks `ctx.Err()` before `handBackFailure`. The only remaining window, a cancel lock taken after the read, is named in the change description's Open risks.
- `go vet` over every changed package is clean.
