---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:447
    summary: runFarmStart refuses every narrowed session even while a listener is live, so a narrowed gate call's background farm start writes the start stamp, its child refuses, and every other gate call's farm start is suppressed for farmStartRetry
    fix: "In runFarmStart (internal/gatecli/farmssh.go), replace the unconditional `if err := hubgeom.RefuseHubDaemonFromNarrowedSession(\"farm listener\"); err != nil { return refuse(\"%v\", err) }` block with one that refuses only when no listener is live: first call `_, live, err := readListener(farmPaths(location))` (the same helper ensureFarmListener in farmroute.go uses), refuse on err with a way forward of re-running the command, and run the narrowed refusal only when `!live`. A live listener then lets the SSH start of the farm's server run from a narrowed session as it did before the change, and startFarmListener keeps refusing the listener start itself. Unverified: that the narrowed domain permits the SSH connection and the farm directory writes the start makes; if it does not, instead skip startFarmInBackground in a narrowed session before it writes the stamp (farmssh.go startFarmInBackground), so no stamp suppresses the prime's starts."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tendercli/deps.go#HubDeps
    summary: a lift from a narrowed session still lists every other pair under spawn_failed, because pairsToPush calls PushOwed, which reads the other pair's git state outside the narrowed domain, before the PushPair skip is reached
    fix: "In HubDeps (internal/tendercli/deps.go), make the PushOwed closure return `false, nil` when `own, narrowed := hubgeom.NarrowedSession(); narrowed && slug != own`, before it calls fabricengine.RunCommitsAhead, so pairsToPush drops the pair silently, as the ErrSpawnSkipped path intends. Keep the PushPair guard as it is. Extend the comment above PushPair to cover PushOwed."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/runpusher/start.go#start
    summary: the diff says in docs/overview.md, runpusher's doc and PATTERN-pair-remote that a narrowed session starts only its own pair's pusher, yet every board write (boardengine board.go spawnSync, events.go SpawnSync) and tendercli's SyncBoardIfOwed still start the board pusher from it, while runpusher alone refuses the board target
    fix: "The board pusher needs only the Bolt checkout, which the narrowed domain grants and the new PATTERN-closed-area text allows. In starter.start (internal/runpusher/start.go), change the narrowed condition to `narrowed && t.Kind != KindBoard && (!t.Pair || t.Slug != slug)`. In internal/runpusher/start_test.go, turn the row ANarrowedSessionReadsNothingForTheBoard into one that expects a spawn (wantSpawn true, no wantNoReads). Reword to say a narrowed session starts its own pair's pusher and the board's, and leaves every other target to the dobby's tick: the Start doc comment and the runpusher/doc.go paragraph, the bullet at pattern/PATTERN-pair-remote.md:25, the docs/overview.md line `of the background pushers it starts only its own pair's`, and the comment above PushPair in internal/tendercli/deps.go."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/tendercli/deps.go#HubDeps
    summary: the lift's narrowed skip of another pair's push and of the prime records push (and F2's owed-read skip) has no test, so a break would spawn another target's pusher in the narrowed domain, where it holds the target's lock and cannot push
    fix: "Add one table-driven tier0 test in internal/tendercli, with t.Setenv of areaengine.SessionNarrowedEnv and agentname.StrandNameEnv (not parallel, saying why). It calls the PushOwed, PushPair and PushPrimeRecords seams of the Deps HubDeps returns, for another pair's slug and for the prime. It asserts PushOwed answers false with no error, and that the two push seams answer tenderengine.ErrSpawnSkipped. Unverified: whether HubDeps can be built over a hubforge fixture at tier0 without git; if it needs git, put the test at tier1 instead."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tenderengine/resume.go#spawnOwed
    summary: the spawnOwed doc still says a seam error is recorded under SpawnFailed, and the Deps PushPair and PushPrimeRecords docs in report.go do not say a seam may return ErrSpawnSkipped, which the lift records in neither list
    fix: "In internal/tenderengine/resume.go, change spawnOwed's sentence `A seam error is recorded under SpawnFailed and never fails the lift.` to `A seam error is recorded under SpawnFailed and never fails the lift, bar ErrSpawnSkipped, which records nothing.` In internal/tenderengine/report.go, add to the PushPair and PushPrimeRecords field docs: `It returns ErrSpawnSkipped when it starts none on purpose.`"
---

### [MEDIUM] A narrowed session's farm start refuses even while a listener is live

**Location:** `internal/gatecli/farmssh.go:447`

**Issue:** From a narrowed session, a gate call finds the listener live, so `ensureFarmListener` starts nothing and `startFarmInBackground` runs.
With no farm connected, `farmStartDue` holds (`farmssh.go:481-483`).
The call touches the start stamp and spawns `lym gate farm start` detached; the child inherits `LYM_AREA_NARROWED` and refuses at line 447.
No SSH start happens, and the fresh stamp keeps every other gate call, the prime's included, from starting the farm's server for `farmStartRetry`.
With a live listener the SSH start starts no hub-wide daemon, and `startFarmListener` already refuses the one start that would.

### [MEDIUM] A narrowed lift still reports every other pair as a failed spawn

**Location:** `internal/tendercli/deps.go#HubDeps`

**Issue:** `pairsToPush` (`internal/tenderengine/resume.go`) calls `deps.PushOwed(slug)` for each uncovered pair before `PushPair` runs.
`PushOwed` is `fabricengine.RunCommitsAhead`, which reads the other pair's worktree and refs (`internal/fabricengine/snapshotpushowed.go:139`), outside the narrowed domain.
Each such read fails, and the pair goes under `SpawnFailed` as "reading what the pair owes failed".
The `ErrSpawnSkipped` change exists to keep those pairs out of both lists.

### [MEDIUM] The board pusher still starts from a narrowed session, contrary to three docs the diff writes

**Location:** `internal/runpusher/start.go#start`

**Issue:** `docs/overview.md`, `internal/runpusher/doc.go` and `pattern/PATTERN-pair-remote.md` now say a narrowed session starts only its own pair's pusher.
`boardengine`'s `spawnSync` runs after every board write (`internal/boardengine/board.go:268`), event appends start it (`events.go:173`), and tendercli's `SyncBoardIfOwed` is left unguarded beside the guarded `PushPrimeRecords`.
All of these start the board's pusher, the same `PusherCommand` with `Board: true`, from a narrowed session.
Only `runpusher` refuses the board target, so that refusal has no effect, and the docs are false.
The board pusher needs only the Bolt checkout, which the narrowed domain grants (`docs/overview.md`, the line above the changed one) and the new `PATTERN-closed-area` text allows.
So admitting it is the change that agrees with the rule, rather than guarding every board write.

### [MEDIUM] The lift's narrowed skip has no test

**Location:** `internal/tendercli/deps.go#HubDeps`

**Issue:** The `runpusher` guard is pinned by the new `TestStart` rows.
The tendercli closures go through `fabricengine.SpawnPairPush` and `SpawnStatusPush` directly, and no test drives them with the narrowed variable set.
A break would start another target's pusher in the narrowed domain.
That pusher would hold the target's lock while unable to push, and it retries quietly, so the target's commits would stay off origin with no notice.

### [LOW] tenderengine's docs do not carry the ErrSpawnSkipped contract

**Location:** `internal/tenderengine/resume.go#spawnOwed`

**Issue:** `spawnOwed`'s doc says every seam error is recorded under `SpawnFailed`.
`recordSpawn` now drops `ErrSpawnSkipped`, and the `Deps` field docs of the two push seams (`report.go`) do not say they may return it.

## Rejected

- code-tests' LOW finding that `TestNarrowedSession`'s `RefuseSpawnOutsideArea` assertion passes without the narrowed check:
  without it, a temp directory reads as no area hub, and `RefuseSpawnOutsideArea` answers nil on Linux and elsewhere, so the test fails.
  The lens's counter-case needs HOME and XDG_CONFIG_HOME both unset, which it did not show the test environment has.
- code-tests' NIT that the `ANarrowedSessionReadsNothingForThePrime` row duplicates the board row:
  once F3 makes the board row expect a spawn, the prime row is the one row left pinning the skip of a target that is not a pair.
- code-tests' NIT that `areaboot_test.go` should be an external test package:
  the package's own tests, among them `areaboot_linux_test.go`, are `package hubgeom`, and the repository's convention governs.
- Handler check, no finding: the diff refuses throughout, which the entry's Idea offers as one of its two ways, and the change description says why.
  Every daemon the entry names gets a refusal or skip that names a way forward.
- Handler check, no finding: the commit bodies match the diff, the range carries no trailers, and the `two-way` door holds.
  The diff changes no record format, config meaning or stored data, and pushes nothing.
  The `area` blast radius covers every path it touches, since each one acts only in a narrowed session.
