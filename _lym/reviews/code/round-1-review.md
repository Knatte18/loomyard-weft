---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/beamcli/hubstop.go#stopAll
    summary: Inside a tent `lym beam stop --all` answers ok with a detached pid; the new refusals reach only the detached child's failures and log, so the hubstop.go site the goal lists never refuses to its caller and the change description's claim that it refuses is false
    fix: "In `stopAll` (internal/beamcli/hubstop.go), after the slug check and before `actingLocation`, add `if tenting.Inside() { return finishVerb[detachedStop](cmd, nil, shuttleengine.NoBrokerRequest(\"lym beam stop --all reaches reed's tmux server\")) }`, importing `internal/tenting` and `internal/shuttleengine` in hubstop.go (both are already imported elsewhere in package beamcli). In internal/beamcli/doc.go's `# stop` section, add a line saying `stop --all` refuses inside a tent, naming the host shell, before it starts the detached stop. The change description's bullet then holds as written."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tendercli/deps.go:87
    summary: HubDeps turns the prime's InProcessReed refusal into a Warn and leaves Deps.Prime nil, so in a hub with no task pairs a tented tender verb (status, pause, resume) and beam stop's pause act as if the prime had no sessions instead of refusing; tendercli's doc also misstates which verbs refuse
    fix: "In `HubDeps` (internal/tendercli/deps.go), where `newShuttlePair(prime)` fails, return the error when `errors.Is(err, shuttleengine.ErrNoBrokerRequest)` (add the `errors` import), and keep the Warn for every other error. Rewrite the closing paragraph of internal/tendercli/doc.go to say that every verb that wires the hub's pairs through `HubDeps` (status, pause, resume, revive, reap) builds the in-process reed engine for each pair and the prime, so inside a tent it refuses, naming the host shell as the way forward."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-strand-broker.md:53
    summary: The new rule says every caller that builds the in-process reed engine outside the seam builds it through InProcessReed, but loom's wire, orch's wireCLI, burler, webster, orchroute and reedcli's list, place-window and watchdog still call reedengine.New, and TestInProcessReed holds only the builder's own refusal
    fix: "In pattern/PATTERN-strand-broker.md's \"Verbs with no request\" section, replace the bullet with: \"A caller whose reed work no broker request covers, and that does not check the tent mark itself, builds the in-process reed engine through `shuttleengines.InProcessReed`, which refuses inside a tent, naming the host shell. A caller that reaches reed's server by another path, or that builds the engine and switches on the tent mark before it uses it, checks the tent mark itself and refuses the same way.\" Change the Held-by line to say that `TestInProcessReed` in `internal/shuttleengines/access_test.go` holds the builder's refusal and its message."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/pairteardown/cancel.go#EndForCancel
    summary: Inside a tent EndForCancel ends the run's registered processes and drift capture before stopPairStrands refuses, EndSession does the same on its skipped-checks path, and endReedSession's gone-worktree branch reaches tmux through EndSessionByName with no tent check at all
    fix: "Add a tent check as the first statement of `EndForCancel` (internal/pairteardown/cancel.go) and of `EndSession` (internal/pairteardown/teardown.go): `if tenting.Inside() { return res, shuttleengine.NoBrokerRequest(\"a pair's teardown reaches reed's tmux server\") }`, importing `internal/tenting` in both files and `internal/shuttleengine` in teardown.go (cancel.go already imports it). Every path of both functions ends at the session end, `Engine.Down` or `reedengine.EndSessionByName`, which reaches reed's server, so no tented call of either completes today. Add one line to the pairteardown package doc saying the session end and the cancel refuse inside a tent before they end anything. Unverified: that no test of these functions runs with the tent mark set; grep the package's tests for `tenting.InsideEnv` before the edit."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/cli.go#start
    summary: Inside a tent `lym beam start` runs hubreconcile.Ensure, which writes, before orchcli.BeamUp refuses
    fix: "In `start` (internal/beamcli/cli.go), after `startTargets` returns and before the `hubreconcile.Ensure` block, add `if tenting.Inside() { return nil, shuttleengine.NoBrokerRequest(\"lym beam start reaches reed's tmux server\") }`, importing `internal/tenting` and `internal/shuttleengine` in cli.go. The nil result keeps `start`'s contract that a nil result is a refusal made before any beam was tried."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:764
    summary: The overview still says every verb that reaches reed takes its access through the shuttleengines seam, which the new InProcessReed route outside the seam contradicts
    fix: "In docs/overview.md, after the shuttle bullet's sentence about the `internal/shuttleengines` seam, add: \"A caller whose reed work no broker request covers builds the in-process engine through `shuttleengines.InProcessReed`, which refuses inside a tent, naming the host shell.\""
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedcli/up.go#DownWorktree
    summary: The goal describes a bug, a tented verb failing late on the socket grant, and the range's only commit carries no Root-Cause trailer
    fix: "The fixer's next commit on this branch carries the trailer `Root-Cause: callers built reed's in-process engine with reedengine.New, or listed or brought up strands through it, with no tent check, so a tented call reached tmux's socket and failed on the grant the tent refuses.` Amending the existing commit is refused, so the trailer goes on a new commit; the location names the DownWorktree site only because a commit has no file location."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/reedcli/cli.go:145
    summary: "wireLocation's refusal reads \"the worktree's in-process reed engine reaches reed's tmux server\", which names no operation"
    fix: "In `wireLocation` (internal/reedcli/cli.go), change the `what` argument to `\"taking a worktree's reed session down\"`; inside a tent only `DownWorktree` reaches `wireLocation`, since the pre-run refuses `detach` and wires the other verbs through `wireTented`."
---

### [MEDIUM] `lym beam stop --all` does not refuse inside a tent

**Location:** `internal/beamcli/hubstop.go#stopAll`

**Issue:** `stopAll` spawns the detached stop and returns `detachedStop{PID}` before any reed step (`hubstop.go:89-95`).
The new refusals, from `reedcli.DownWorktree` through `wireLocation`, from `orchcli.BeamDown` and from tender's `HubDeps`, arise only in the detached child.
`runHubStop` records each as one of its `Failures` and goes on, and the child's envelope goes to lym's log.
The tented caller gets an ok answer and never sees the host-shell way forward.
The goal lists `internal/beamcli/hubstop.go:66`, and `_lym/landing/summary.md` claims that `lym beam stop --all` refuses.

### [MEDIUM] Tender's HubDeps turns the prime's refusal into a warning

**Location:** `internal/tendercli/deps.go:87`

**Issue:** A task pair's refusal comes back from `HubDeps`, but the prime's is logged as "the prime does not wire, so its sessions are not listed", and `Deps.Prime` stays nil.
`tenderengine.Status` leaves out the prime's scope when `Deps.Prime` is nil (`tenderengine/resume.go:730`), and `resumePair("")` returns nil (`resume.go:427-430`).
So in a hub with no task pairs, a tented `lym tender status`, `pause` or `resume` reports or acts as if the prime had no sessions, where the goal asks for a refusal naming the host shell.
`internal/tendercli/doc.go` says that a verb reaching the pair's strands refuses.
In fact every `HubDeps` verb, `status` included, refuses once a task pair exists, and none refuses when no task pair exists.

### [MEDIUM] PATTERN-strand-broker's new rule does not hold for the code

**Location:** `pattern/PATTERN-strand-broker.md:53`

**Issue:** The bullet says a caller that builds the in-process reed engine outside the seam builds it through `shuttleengines.InProcessReed`.
`reedengine.New` is still called outside the seam at `internal/loomcli/wiring.go:707`, `internal/orchcli/cli.go:292`, `internal/burlercli/wiring.go:209`, `internal/webstercli/wiring.go:342`, `internal/orchroute/live.go:61`, `internal/reedcli/list.go:104`, `internal/reedcli/placewindowchild.go:207` and `internal/reedcli/watchdog.go:370`.
The change description keeps loom's `wire` and orch's `wireCLI` that way on purpose.
The Held-by line says `TestInProcessReed` holds the rule, but that test checks only the builder's refusal and its message, not which builder callers use.

### [MEDIUM] Pair teardown refuses inside a tent only after ending processes, and its gone branch has no check

**Location:** `internal/pairteardown/cancel.go#EndForCancel`

**Issue:** Inside a tent, `EndForCancel` runs `endOwnedUnderWriteLocks`, which ends the run's registered processes, and then `killCapture`.
Only after those does `stopPairStrands` reach `t.reedEngine` and refuse (`cancel.go:77-123`, `:242`).
`EndSession` refuses early on its normal path, through `waitQuiet` → `probeQuiet` → `reedEngine` (`teardown.go:923`).
When `driverChecksSkipped` holds, it skips that probe: it runs `endOwnedBeforeSession`, `killCapture` and `seizeLoop`/`killLoop`, and only then reaches `endReedSession`.
For a gone task worktree, `endReedSession` calls `reedengine.EndSessionByName` on the hub's tmux server with no tent check (`reedsession.go:98-107`).
That path still fails on the refused socket grant, which is the failure the goal sets out to remove.

### [LOW] `lym beam start` reconciles the hub before its tent refusal

**Location:** `internal/beamcli/cli.go#start`

**Issue:** `start` runs `hubreconcile.Ensure` (`cli.go:420-425`) before `orchcli.BeamUp` refuses through `wireHostCLI`, so a tented call writes before it is refused.
The reconcile is idempotent, so the effect is small.

### [LOW] The overview still names the seam as the only reed access

**Location:** `docs/overview.md:764`

**Issue:** The shuttle bullet says every verb that reaches reed takes its access through the `internal/shuttleengines` seam.
The diff documents a second route, `InProcessReed`, and direct tent checks, and the overview does not mention either.

### [LOW] No Root-Cause trailer on a bug fix

**Location:** `internal/reedcli/up.go#DownWorktree`

**Issue:** The amended entry describes a defect: a tented verb fails late on the refused socket grant instead of refusing with the host shell named.
The rubric asks for a `Root-Cause:` trailer when a decision record alone asks for a bug fix, and commit `d5d5c0305cb9` carries none.

### [NIT] wireLocation's refusal names no operation

**Location:** `internal/reedcli/cli.go:145`

**Issue:** The composed refusal reads "the worktree's in-process reed engine reaches reed's tmux server; run the verb from a host shell, outside the tent".
Every other new site names what the caller was doing; this one names the mechanism.

## Rejected

- Loom run's group pre-run and arm run before `loomPreRun`'s tent check (code-correctness 7): arm only builds the engine, which touches no socket, and the group pre-run's reconcile serves every loom verb, the tented ones included. The check is the first step that run itself takes.
- Adopt's beam-steps warning names `lym beam start root` as its way forward (code-correctness 5): the wrapped refusal in the same warning names the host shell, and adopt goes on by design past a failed beam step.
- The beamcli doc gap (code-affected-set 5) is folded into F1, whose fix updates the doc. The `_lym/landing/summary.md` claim (code-affected-set 3) is folded into F1 too, since the code fix makes the claim true.
- The tendercli doc mismatch (code-affected-set 2) is folded into F2.
- The skipped-path `EndSession` ordering (code-correctness 4) is folded into F4.
- No test drives the direct tent checks in `loomPreRun`, `BeamUp`/`BeamDown` or `HubStrands`. The rubric counts a missing test as a finding only where the behaviour broke before or guards something critical, and a refusal's wording and placement guard neither.
- Merge danger: `two-way` holds, since the diff changes no record or board format or config meaning, deletes no data and pushes nothing. `reed` covers the blast radius, since outside a tent `InProcessReed` builds the same engine as before. The batten refactor keeps each site's calls, and `reedGeom` is still bound where `SetRevival` and `NewRunner` need it.
- `lym area boot-session` is not over-refused: the area supervisor's launcher starts it without a Session start, so `LYM_TENTED` is unset there.
- `reedcli.wireLocation` does not over-refuse: inside a tent the pre-run uses `wireTented`, `detach` is refused before it reaches `wireLocation`, and `DownWorktree`'s callers, the hub stop and the dobby's `CloseParked`, run on the host.
- `orchcli.callerStrand` drops `HubStrands`'s error, but its only caller is `rc-on`, which orch's pre-run refuses inside a tent first.
