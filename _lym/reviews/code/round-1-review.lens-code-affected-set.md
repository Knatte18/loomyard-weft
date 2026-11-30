```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff I traced everything that calls, reads or describes it, and checked whether the diff left any of it wrong.

**Affected set per change**

- **`pushRidingOutBusyLock` signature** (now takes `waitPath`, `now`).
  - Callers: its only production caller, `PushTask` at `internal/loomcli/landingdeps.go:547-554`, is updated.
  - Tests: `TestPushRidingOutBusyLock` is updated. Covered.
- **Which pushes go through this retry.**
  - `PushTask` is called by `pushTask` in `internal/landingshed/finalize_pr.go:170`. That function serves Finalize (`finalize_pr.go:474`) and PR-Review (`prreview.go:219, 264, 745`), so both rows get the record.
  - Other task-branch pushes don't use this retry and write no record. They are `pullRequestRecordCommitter` (`landingdeps.go:597`), beam `PushBeam` (`beamcli/deps.go:383`) and the pusher (`loomcli/pusher.go`). They are out of scope: the decision names only the task-branch push riding out a busy lock. Covered.
- **New record `push-lock-wait.json` under `LoomScratchDir`.**
  - PATTERN-lym-files: loom scratch is listed as a `.lym` cache (`pattern/PATTERN-lym-files.md:24`).
  - The `path + ".lock"` ban covers tracked files only (`:96-99`), and `sheddriver` uses the same form for its `.lym` record.
  - PATTERN-tolerant-records: the record is written and read through `internal/state`.
  - Covered.
- **Waiting hook order** (`reviewWaitingFor`).
  - The spec's list (`contracts/specs/loom-status-spec.md:155-160`) and its render lines (`:177-178`) are updated.
  - The reviewstatus.go file header and the doc of `reviewWaitingFor` are updated.
  - The spec sentence naming the note's sources (`:188`) is not updated. Finding 2.
- **Readers that treat a live parent lock wait as activity.**
  - `agentActivityFor` (`internal/loomcli/looparm.go:235-241`, wired at `arm.go:490` into the step idle timeout) does not read the push lock wait. Finding 1.
  - The battencli activity read (`internal/battencli/wire.go:753-758`) does not read it either. Finding 1.
- **Checklist drive-wait line.**
  - Same reading as the other `ReadDriveWait` readers: `arm.go:756`, `parkwait.go:99`, `beamcli/dobbydeps.go:688`, `battencli/dobbyreads.go:179`.
  - No contract spec describes the checklist wait line. `docs/overview.md:2076` says only "Then come the state and wait lines", which is still true.
  - The cobra Long help is updated. Covered.
- **Commit messages.** Both fix commits carry a `Root-Cause:` trailer. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. Covered.
- **Change description's claim that the network wait is shown on the checklist only.** `lym loom status` already carries it. Finding 3.

**Findings**

1. **LOW · design** — `internal/loomcli/looparm.go:225` (`agentActivityFor`) and `internal/battencli/wire.go:753`
   - A live push lock wait does not read as activity, though a live parent lock wait does.
   - Finalize is not in `OperatorWaitRows` (`internal/loomshed/operatorwait.go:14`). A Finalize step riding out a busy push lock for about 4.5 minutes therefore shows no activity to the step idle timeout (floor 1 minute, `internal/loomengine/config.go:31`).
   - The batten dobby view (`wire.go:753-758`) has the same gap.
   - The gap predates this diff. The new record is what would let these readers see the wait.
   - Evidence: `looparm.go:217,235-241`; `wire.go:753-758`; `finalize_pr.go:474`.
2. **NIT · consistency** — `contracts/specs/loom-status-spec.md:188`
   - The sentence "The note is read from the markers, the wait records, the parent lock wait record and the round store" names the parent lock wait record but not the new push lock wait record.
   - That leaves the list of sources incomplete. The fix is to name the push lock wait record, or to fold both into "the lock wait records".
   - Evidence: `loom-status-spec.md:158-160,188`.
3. **MEDIUM · consistency** — `_lym/landing/summary.md:35-36`
   - It claims "The driver's network wait is shown on the checklist only", with status's envelope carrying only the failure and state.
   - In fact `lym loom status`'s extras already put a live driver's `DriveWait` under `waiting` (`internal/loomcli/arm.go:755-762`, `extras["waiting"] = wait` when `standing && !driverGone`).
   - The fix is to correct the claim.
   - Evidence: `arm.go:755-762`.

**Tool calls**

1. Grepped `OperatorWaitRows`, the callers of `agentActivityFor` and `runWaitsOnOperator`: needed to know which rows count as activity and where the idle timeout is wired.
2. Grepped the docs for descriptions of the checklist wait line or the loom scratch records: needed to find docs the diff might leave stale.
3. Read `finalize_pr.go` around `pushTask` and grepped the idle-timeout config: needed to find which row runs `PushTask` and the timeout floor.
4. Read `docs/overview.md`'s checklist passage and listed the functions in `finalize_pr.go`: needed to check the overview's wording.
5. Grepped the callers of `pushTask` and the idle-timeout floor constant: needed to confirm Finalize and PR-Review both reach the retry.
