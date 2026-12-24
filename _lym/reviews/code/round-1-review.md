---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: "internal/actionengine/keeper.go#StartNext"
    origin: "lens:code-correctness"
    summary: "The start never checks for a standing adopt hold while this machine owns the prime, so a ready action starts, gives way in the runner and starts again for as long as the hold stands."
    fix: "Add a field to `Reading` in internal/actionengine/keeper.go that reports a standing adopt hold, documented like `FrontOpen`. Set it in `readBoard` (internal/actioncli/hub.go) from the owners it already reads, as `len(owners.Holds) > 0`; an adopt-fix hold exempts only its fix task, which is never an action. In `StartNext`, return an empty line when that field is set, beside the check of `FrontOpen`. Leave `SettleRunning` as it is, and keep the runner's own check in `readStanding`, which covers a hold written after the start. Name the adopt hold in the comment on `ActionDeps.StartNext` in internal/dobbyengine/actions.go and among the holds of the action step in internal/dobbyengine/doc.go."
  - id: F2
    severity: BLOCKING
    class: design
    location: "internal/actionengine/runner.go#pull"
    origin: "lens:code-correctness"
    summary: "A hub pause that stands when the pull starts blocks the pull's git call with no limit while the runner holds the land, parent and prime locks, so neither the pause nor the 10-minute bound ends it."
    fix: "Make a pause and the bound both end the pull. (1) In `pull` in internal/actionengine/runner.go, read `a.Waits.PauseRequested` once the prime lock is held and before `a.Pull`: a pause ends as `notStarted(a.Waits.PausedReason(...))`, a read error as `failed`. (2) In the `Pull` seam of `hubRunner` (internal/actioncli/hub.go), build a gate with `tendercli.PassGate(prime, \"\")`, set its `Sleep` to return an error at once instead of sleeping, and call `battencli.PullPrime` with `pauserecord.WithGate(ctx, gate)`; a carried gate's wait ends with its context, where the installed gate's wait never ends. When `PassGate` reports false, pass ctx as it is. (3) When `a.Pull` returns an error, read `PauseRequested` again and end as `notStarted` when a pause stands, before judging the bound or the refusal. internal/actioncli can import internal/tendercli, which does not depend on it. Unverified: that the error of the gate's `Sleep` ends every fetch of the pull rather than being retried."
  - id: F3
    severity: MEDIUM
    class: design
    location: "internal/actionengine/record.go#observe"
    origin: "lens:code-correctness"
    summary: "A runner that claims its run between the two reads of `observe` reads as dead, so the dobby settles a healthy run as failed."
    fix: "In `observe` in internal/actionengine/record.go, compare the runner of the two reads. When the second record names a runner the first did not, that runner claimed the run just now, so set `runnerLives` to true and let the next tick judge it. A result on the second record still wins, since `judge` reads the result first. Say the reason in the comment that already explains the order of the reads."
  - id: F4
    severity: MEDIUM
    class: design
    location: "internal/dobbyengine/loop.go#tick"
    origin: "lens:code-correctness"
    summary: "The settling runs only on a scheduling tick and after steps that can return an error, so an owed catch-up or a failing earlier step leaves a finished action running, though D5 has the dobby settle on each tick."
    fix: "Split `actionStep` in internal/dobbyengine/actions.go into a settling step and a start step. In `tick` (internal/dobbyengine/loop.go), call the settling step right after `scheduling` is computed and before `drivePasses`, under `!d.adoptHolds && moving == \"\"`, with its own `logger.Episode` through `stepFailed`; keep the start step where `actionStep` stands now. The two conditions stay because another machine owns the prime under the adopt hold and the hub's paths move under an anchor change. Skip the start on a tick whose settling failed, as `actionStep` does today. Rewrite the comments on the step in actions.go, on `tick`, and in the action step's section of internal/dobbyengine/doc.go to say which holds stop the settling. In internal/dobbyengine/actions_test.go, drive the `AnOwedCatchUp` row through the whole tick, so it fails when `tick` skips the settling; unverified: how the pass harness makes a catch-up stay owed through a tick, since its `Deps.CatchUp` seams were not read."
  - id: F5
    severity: MEDIUM
    class: design
    location: "internal/fabriccli/anchor.go:484"
    origin: "lens:code-affected-set"
    summary: "An anchor change of the prime ends an action's runner that still waits for the land lock or the parent lock, and the action settles as failed although its script never started."
    fix: "Wait the runner out rather than spare it: its lock paths come from the anchor it was started under, so a spared runner would go on with stale paths. Add a seam beside `ViewActions` in `anchorDeps` (internal/fabriccli/anchor.go) that lists the live records with `runproc.RoleActionRunner` under the owners of the dobbies' worktrees, and wire it in internal/fabriccli/anchordeps.go like `ViewActions`. In the wait loop ahead of `AcquireParentLock`, treat a listed runner as busy with a note of its own that names the action from the record's argv, and leave the loop only once passes, hub view actions and runners are all absent. Give the fake deps in internal/fabriccli/anchor_test.go the new seam."
  - id: F6
    severity: LOW
    class: consistency
    location: "pattern/PATTERN-daemon-wakeups.md:29"
    origin: "lens:code-affected-set"
    summary: "The list of unbounded waits still places the land-lock wait in internal/battenshed/land.go, which no longer holds it, and does not name the action runner that shares it."
    fix: "In pattern/PATTERN-daemon-wakeups.md, change the entry `batten's Land row land-lock wait in internal/battenshed/land.go` to name `internal/battenshed/primewaits.go` and both users of the wait, batten's Land row and the runner of an action's script. The poll it describes, from one second doubling to thirty, still holds."
  - id: F7
    severity: LOW
    class: consistency
    location: "internal/hibernatecli/deps.go:180"
    origin: "lens:code-affected-set"
    summary: "Four comments still say that only a landing holds the land lock, which the runner of an action's script now holds too."
    fix: "Reword the comments on `landLockHeld` (internal/hibernatecli/deps.go), on `LandLockHeld` (internal/hibernateengine/request.go) and on `LandLock` in both internal/shedrun/paths.go and internal/battencli/paths.go, so they say the lock is held by one landing or one run of an action's script. Change no code."
  - id: F8
    severity: LOW
    class: consistency
    location: "internal/boardcli/cli.go:350"
    origin: "lens:code-affected-set"
    summary: "The help of `lym board prune` says it removes every task whose status is done, and does not say that a done action stays for a week after it settled."
    fix: "In the `Long` text of `pruneCmd` in internal/boardcli/cli.go, add that a done action is kept for 7 days after it settled."
  - id: F9
    severity: LOW
    class: consistency
    location: "pattern/PATTERN-lym-files.md:23"
    origin: "lens:code-affected-set"
    summary: "The list of run-related caches under `.lym` leaves out the new run records and logs of the board's actions."
    fix: "In the list that opens with `Everything else run-related under .lym is a cache` in pattern/PATTERN-lym-files.md, add the run records and logs of the board's actions under the Bolt checkout's `.lym/action/`."
  - id: F10
    severity: NIT
    class: consistency
    location: "internal/battenshed/primewaits.go:16"
    origin: handler
    summary: "The comment on `PrimeWaitBound` names the clean wait and the push wait alone, while the constant also bounds the runner's wait for the prime lock and its pull."
    fix: "Reword the comment on `PrimeWaitBound` in internal/battenshed/primewaits.go so it says the constant bounds each single step that brings the prime level with origin, instead of listing two of them."
---

The runner, the record and the board writes follow D3 to D6 closely, and Land behaves and words its stops as before.
Two gaps block: the start ignores a standing adopt hold, and a hub pause can hold the runner in its pull with every lock taken.

I ran the gate on the changed packages.
Tier 0 passed for `actionengine`, `actioncli`, `dobbyengine`, `boardengine`, `battenshed`, `battencli` and `runproc`: 4297 passed, 0 failed, 23 skipped.
Tier 1 passed for `actioncli`, `battencli`, `boardengine` and `fabriccli`: 2836 passed, 0 failed.
The detached start by a live dobby was not driven, since `launchRunner` refuses under a test binary.
F1 to F5 were found by reading the code, not by reproducing them.

### [BLOCKING] A standing adopt hold does not hold the start

**Location:** `internal/actionengine/keeper.go`, `StartNext`; the reading is built in `internal/actioncli/hub.go`, `readBoard`

**Issue:** D3 starts an action only while "no adopt hold stands".
The dobby's `adoptHolds` is set only while another machine owns the subject (`internal/dobbyengine/handover.go:64`).
The hold itself stands until the adopt's check is green (`internal/boardengine/registry.go`, `HoldKindAdopt` and `HoldKindAdoptFix`), so it also stands after this machine has taken the prime over.
A task's start sees it through `owners.HoldOf` (`internal/battencli/dobbyreads.go:869`), but `readBoard` reads the owners and passes no hold on.
The runner does check it in `readStanding` and ends as "not started", so the dobby releases the action again and the next `StartNext` starts it again.
Each round writes the board twice, takes the land and parent locks and pulls the prime.
It also departs from the declared text of `PATTERN-dobby-runs`: "an adopt holds the hub until its check is green".
Both the correctness and the scope lens found this.

### [BLOCKING] A hub pause can hold the runner in its pull with every lock taken

**Location:** `internal/actionengine/runner.go`, `pull`

**Issue:** `lym beam dobby` carries `RunProcessAnnotation` (`internal/beamcli/cli.go:586`), so `InstallNetworkGate` marks its environment (`internal/tendercli/gate.go:56`).
`launchRunner` hands that environment on without the strand name alone, so the runner's own gate holds its network calls under a pause (`heldByPause`).
`gateFor` (`internal/pauserecord/hold.go:352`) gives a call with no carried gate the installed one, whose wait runs on `context.Background()`, so `pullCtx` does not end it.
When both locks are free and the prime is clean, no wait reads the pause before the pull.
The runner then sits in the fetch with the land, parent and prime locks held until the hub resumes.
A hub pause is confirmed only once the land lock is free (`internal/hibernateengine/watch.go`, `confirmed`), so that pause is never confirmed.
D4 asks that a pause frees both locks at once and that the pull ends after 10 minutes.

### [MEDIUM] A claim between two reads settles a live run as failed

**Location:** `internal/actionengine/record.go`, `observe`

**Issue:** The first read finds no runner, so `runnerLives` is false.
When the runner claims the run before the second read, the record then names a runner that counts as dead, and `judge` answers "the runner ended without an outcome".
The live runner later finds that the board no longer names its run and starts no script.
The action stays failed until someone releases it again.
The window is short, but it opens on each tick that looks at a run not yet claimed.

### [MEDIUM] The dobby does not settle on each tick

**Location:** `internal/dobbyengine/loop.go`, `tick`, the `actionStep` call

**Issue:** `actionStep` runs only while `scheduling` holds, so an owed catch-up, such as one with origin out of reach, stops the settling with the start.
An error from `drivePasses`, `tearDownLeftovers`, `settleParkedRuns` or `resumeParkedRuns` also returns before it.
A finished action then stays `running`, what waits on it keeps waiting, and a dead runner's stray script runs on.
The comment on `actionStep` says every hold "holds the start alone", which `tick` contradicts.
The `AnOwedCatchUp` row calls the step directly, so it passes on a path `tick` does not take.

### [MEDIUM] An anchor change ends a waiting runner

**Location:** `internal/fabriccli/anchor.go:484`

**Issue:** For the prime, `EndDobbies` reaches `runproc.EndSparing` under the hub's owner and spares only pushes, syncs and the orch.
The verb holds the parent lock at that point, so a runner that runs its script is safe.
A runner that waits for the land lock or queues for the parent lock is ended without an outcome, and its action settles as failed.
The board entry asks that an end of every process of the hub's owner "must spare or knowingly end the runner".
The loop above the lock waits for passes and hub view actions, but for no runner.

### [LOW] PATTERN-daemon-wakeups names the old file of the land-lock wait

**Location:** `pattern/PATTERN-daemon-wakeups.md:29`

**Issue:** The wait moved to `internal/battenshed/primewaits.go`, and the runner uses it too.
The diff updated the list in `cmd/lym/daemonwakeups_test.go`, but not this one.

### [LOW] Comments still give the land lock to landings alone

**Location:** `internal/hibernatecli/deps.go:180`

**Issue:** This comment and those in `internal/hibernateengine/request.go`, `internal/shedrun/paths.go` and `internal/battencli/paths.go` became wrong once the runner took the same lock.

### [LOW] The prune help does not name the kept actions

**Location:** `internal/boardcli/cli.go:350`

**Issue:** `Store.Prune` keeps a done action for a week after it settled, while the help promises that every done entry goes.

### [LOW] PATTERN-lym-files leaves out the action runs

**Location:** `pattern/PATTERN-lym-files.md:23`

**Issue:** The list names the other run-related caches under `.lym`, and the diff adds `.lym/action/` without adding it there.

### [NIT] The comment on PrimeWaitBound names two of its four uses

**Location:** `internal/battenshed/primewaits.go:16`

**Issue:** `runner.go` also bounds the prime lock wait and the pull with this constant.

## Focus verdicts

1. The dobby's tick and its action step: defect, F4.
2. The start conditions from the step to the board write: defect, F1. Dependencies, park and a running action are read again under the board's lock.
3. Board writes on a running action: not a defect. Status changes, removal, rename and changes of its script or `depends_on` by others are refused. A replay merges `status` and the `action_*` keys as separate fields; I read that and drove no conflict between two machines.
4. The runner, the record and the keeper against D4 and D5: defect, F3. The order of the locks and of recording before freeing them holds.
5. The 10-minute limits: defect, F2. A local git call that hangs is not ended by its context either; that is a limit `gitrepo.NewContext` states itself, and I raise no finding on it.
6. The move of Land's waits and effects: not a defect. The reasons read as before, and `TestLand_Outcomes` still drives the moved waits.
7. Process ends and the runner's registration: defect, F5. `EndSubject` spares the runner.
8. The integration test: not a defect. It passed in tier 1; the detached launch is outside what it covers.
9. The documents against the code: defects, F6 to F10. The declared PATTERN texts landed as declared.

## Rejected

- Hibernate's wait reason does not name an action that holds the land lock (affected-set lens, part of its F3): the record's Constraints ask for it, but the board entry's Delivers list does not, and no hibernate package is in its scope. Only the stale comments are kept, as F7.
- The affected-set lens rated the stale entry in `PATTERN-daemon-wakeups` MEDIUM: kept as F6 at LOW, since the poll it describes is unchanged and only the file name is wrong.
- The scope lens asked for the adopt hold to be judged under the board's write lock as well: not required, since the runner reads the hold again under both locks.
