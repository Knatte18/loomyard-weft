---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/battenshed/innerrun.go:353
    summary: "The Call doc comment still says a respawn is safe because the bootstrap is idempotent against a live driver and never stacks a second driver, and that any deps.Spawn error is a hard error; the late-driver path now respawns while a lockless driver lives, which starts a second `lym loom drive`, and yields on ErrChildDriverStarting"
    fix: "In internal/battenshed/innerrun.go, Call's doc comment: replace the two lines at 353-354 (\"Re-spawning a running child with neither is safe, because the bootstrap it runs is idempotent against a live driver.\" / \"It never stacks a second driver.\") with lines saying a respawn is safe because only one driver can hold the driver lock: a driver that starts while another holds it, or wins the lock race after it, refuses at once and exits, so at most one drives the run, and the respawn cap bounds how many are started. At line 368 change \"An error from deps.Spawn is a hard error, not Stuck\" to \"An error from deps.Spawn other than ErrChildDriverStarting is a hard error, not Stuck\"."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/start.go:511
    summary: "No test pins that the handshake deadline refusal carries kind driver_starting; dropping the kind brings back the fixed bug, batten failing Run-Shed while the inner run drives on, and TestDispositionForHandshake and the TestChildSpawnError row cannot catch it"
    fix: "In package loomcli, move the message and the field map built at internal/loomcli/start.go:511-514 into a function in internal/loomcli/bootstrap.go, driverStartingRefusal(driverLogPath string) (string, map[string]any), and call it at start.go:514 as output.ErrFields(out, message, fields). In internal/loomcli/bootstrap_test.go (package loomcli), add one assertion beside TestDispositionForHandshake's Deadline row that driverStartingRefusal(\"/log\")'s fields[\"kind\"] equals the literal \"driver_starting\", written as a literal so the test does not derive it from shedrun.StartDriverStartingKind. If the operator prefers no seam for a refusal this narrow, raise a `No test seam` record instead; that choice is the run parent's."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battenshed/deps.go:169
    summary: "The Spawn field doc still says Spawn must be idempotent against a driver that is already alive, while the same comment now names a refusal for a live driver that has not taken its lock, and a respawn then starts a second driver process"
    fix: "In internal/battenshed/deps.go, InnerRunDeps.Spawn's doc, change \"Spawn must therefore be idempotent against a driver that is already alive:\" to say Spawn must never put a second driver to work beside a live one; a driver that holds no lock yet may get a second driver process started, and the one that loses the driver lock exits. Keep the next line about a bootstrap killed after its driver came up."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedrun/paths.go:143
    summary: "StartDriverStartingKind's doc calls it a refusal of `lym loom start` and `lym loom resume`, but only start's go-arm handshake emits it; resume spawns the Go driver with no handshake (internal/loomcli/resume.go:158-166)"
    fix: "In internal/shedrun/paths.go, change the first line of StartDriverStartingKind's doc to \"StartDriverStartingKind is the envelope \\\"kind\\\" of the `lym loom start` refusal.\" and leave the rest of the comment as it is."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/doc.go:107
    summary: "The loomcli package doc and docs/overview.md list every start and resume refusal kind and how batten handles them, but neither gains driver_starting or batten's yield-and-adopt of a late driver"
    fix: "In internal/loomcli/doc.go, after the line \"A pane holding a draft or an active operator is refused with the retryable kind `driver_busy`.\" (line 107), add a line saying a spawned Go driver still alive without its driver lock when the handshake's wait ends is refused with the retryable kind `driver_starting`, and the driver is left running. In docs/overview.md, after the sentence ending \"without recording the approval as acted on.\" (around line 1287), add a sentence saying `start` refuses with the retryable kind `driver_starting` when its spawned Go driver is alive but has not taken its driver lock within the handshake's wait, and that batten's Inner-Run then yields and adopts that driver on a later pass once it holds the lock."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battenshed/innerrun_test.go#TestInnerRun_LateDriverIsAdoptedOnALaterCall
    summary: "TestInnerRun_LateDriverIsAdoptedOnALaterCall is a narrow test: its second Call repeats TestInnerRun_AdoptsARunningChildWithADriver's HeldDriverLockIsAdopted row, and its first Call fits as a row of TestInnerRun_SpawnsUntilASpawnIsConfirmed"
    fix: "Delete TestInnerRun_LateDriverIsAdoptedOnALaterCall from internal/battenshed/innerrun_test.go. In TestInnerRun_SpawnsUntilASpawnIsConfirmed, add a field wantYield bool and the row {name: \"RunningUnconfirmedLateDriverYieldsUnconfirmed\", status: running, spawnErr: fmt.Errorf(\"%w: exit status 1\", ErrChildDriverStarting), wantSpawns: 1, wantConfirmed: false, wantYield: true}. Capture Call's outcome and error instead of discarding them, and for a wantYield row assert outcome == shedengine.Yield and err == nil. Unverified: that the moved assertion still fails on the old code once the yield branch is removed. The old code returns a hard error there, so the err == nil check should catch it; run the row against a reverted branch to confirm."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/battenshed/innerrun.go:546
    summary: "A spawn refused with ErrChildDriverStarting returns Yield without the cancelErr check every other post-spawn path makes, so a cancelled context reads as an ordinary yield; the lym CLI never cancels its context, so this is unreachable today"
    fix: "In internal/battenshed/innerrun.go, Call, inside `if driverStarting {` before `return shedengine.Yield, shedengine.OutputPointer{}, nil` (line 546-547), add `if cerr := cancelErr(ctx, p.name); cerr != nil { return \"\", shedengine.OutputPointer{}, cerr }`."
---

### [MEDIUM] Call's doc still says a respawn never stacks a second driver

**Location:** `internal/battenshed/innerrun.go:353`

**Issue:** The doc comment says a respawn is safe because the bootstrap is "idempotent against a live driver", and that it "never stacks a second driver".
That stopped being true on the path this diff adds.
A driver that is alive but holds no lock is not seen by `driverAtWork`, so the next pass respawns, and `lym loom start` spawns another `lym loom drive` (`internal/loomcli/start.go:469-480`).
The change description itself says "each respawn may start another driver".
It is still safe, but for a different reason: the driver lock admits one driver and the loser refuses (`internal/loomcli/drivewiring.go:51`).
The disposition paragraph at line 368 also still calls every `deps.Spawn` error a hard error.

### [MEDIUM] No test pins the `driver_starting` kind on the handshake refusal

**Location:** `internal/loomcli/start.go:511`

**Issue:** The fix depends on loomcli emitting `kind: driver_starting` at the deadline.
`TestDispositionForHandshake` (`internal/loomcli/bootstrap_test.go:329`) checks only that the deadline refuses.
`TestChildSpawnError`'s new row starts from output that already carries the kind.
A change that drops or renames the kind at `start.go:514` passes every test and brings back the reported bug.
The rubric caps a missing test for a fixed behaviour at MEDIUM.

### [LOW] The Spawn field doc still asks for idempotence against any live driver

**Location:** `internal/battenshed/deps.go:169`

**Issue:** "Spawn must therefore be idempotent against a driver that is already alive" sits in the same comment as the new lines that name a refusal for a live but lockless driver.
After that refusal, the respawn starts a second driver process.

### [LOW] StartDriverStartingKind claims `lym loom resume` too

**Location:** `internal/shedrun/paths.go:143`

**Issue:** The only emitter of the kind is the go-arm handshake in `runDriverSpawnAndWait` (`internal/loomcli/start.go:509-514`).
`lym loom resume` spawns the Go driver and succeeds without a handshake (`internal/loomcli/resume.go:158-166`), so it never returns this refusal.

### [LOW] The package doc and docs/overview.md omit the new refusal kind

**Location:** `internal/loomcli/doc.go:107`

**Issue:** `internal/loomcli/doc.go:100-117` and `docs/overview.md:1278-1290` list each start and resume refusal kind (`owned_elsewhere`, `paused`, `driver_busy`, `driver_not_parked` and `merge_in_progress`) and how batten treats the retryable ones.
The diff adds `driver_starting` and batten's yield-and-adopt handling of it, but neither text mentions them.

### [LOW] The late-driver test is narrow and half-redundant

**Location:** `internal/battenshed/innerrun_test.go#TestInnerRun_LateDriverIsAdoptedOnALaterCall`

**Issue:** The second Call adopts a running, unconfirmed child whose driver lock is held.
`TestInnerRun_AdoptsARunningChildWithADriver`'s row `HeldDriverLockIsAdopted` (`innerrun_test.go:644`) already pins that.
Only the first Call is new behaviour, a yield with no confirmation, and it belongs as a row in the spawn-confirmation table.

### [NIT] The late-driver yield skips the cancel check

**Location:** `internal/battenshed/innerrun.go:546`

**Issue:** Every other return after the spawn checks `cancelErr` first, so a cancelled context ends the Call with the cancel error.
The new yield branch does not.
Production never cancels the context (`innerrun.go:31`), so this only makes the branches consistent.

## Focus verdicts

- **Every caller of `InnerRunDeps.Spawn`.**
  `resumeAwaitingChild` (`innerrun.go:1093`) and `binaryRestep` (`innerrun_binaryrestep.go:137`) do not treat the new sentinel specially.
  Neither reaches the deadline refusal in practice.
  They spawn only over an awaiting, blocked or failed status, and `start`'s `halted()` seam (`start.go:493-499`) reads that as not running on the first poll and proceeds.
  The deadline is reachable only for a running status, which is the mustSpawn path the diff changes.
  On that path the refusal writes no spawn confirmation, touches no decision-acted marker, counts a respawn toward `respawnCap`, and yields.
  A late driver is adopted through `driverAtWork` on a later pass, so batten no longer stays failed, as the board entry asks.
- **The early `Yield`.**
  A first spawn yields before any status read.
  The next pass reads the bootstrap-seeded running status and adopts or respawns.
  The skipped steps, marker cleanup, `observeState`, notices, pause and owner, all run on that next pass.
  `saveMemory` is deferred, so the respawn count is persisted.
  No state is left stale beyond one pass, apart from F7.
- **A respawn while a slow driver lives.**
  The second bootstrap spawns a second driver.
  The driver log is opened for append (`drivewiring.go:477`), so nothing is truncated.
  Whichever driver loses the lock refuses at once.
  The second bootstrap's handshake checks `lockHeld` first and so succeeds whichever driver won.
  Stacking is bounded at one first spawn plus `respawnCap` respawns, and a status or progress write resets that count.
  The change description's bounded-stacking claim holds.
  The `Call` doc's idempotence claim does not, which is F1.
- **The text describing the refusal.** F1, F3, F4 and F5.
  The new message names a way forward as `PATTERN-refusal-way-forward` asks, and names no denied step.
- **Merge danger.** No finding.
  The kind is additive, and only `battencli` reads it.
  An older batten reading the new envelope, or a newer batten reading the old one, falls back to the earlier hard failure, so `two-way` holds.
  What the diff can break is batten's Run-Shed handling, so the one-word blast radius `batten` covers it.

## Rejected

- `internal/loomcli/smoke_test.go:587` still says "Only awaitRunLockDeadline is a genuine refusal". The deadline still refuses, so the comment is not wrong, and nothing was raised.
