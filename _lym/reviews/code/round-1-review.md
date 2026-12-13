---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/outsidesteps.go#outsideRunStepsWarning
    summary: The steps warning and the docs beside it still say a run's session is refused hub-wide config writes and task creation on another hub, with no sandbox exception, so a task asking a run to configure a listed sandbox hub is told to hand the step to the orch.
    fix: "In internal/boardengine/outsidesteps.go, extend the warning text of outsideRunStepsWarning so it says those steps are refused unless the run's own hub lists the written hub in creel.sandbox_hubs. Render the key through creelconfig.KeyName(creelconfig.SandboxHubsKey); it is unverified whether boardengine may import internal/creelconfig without a cycle, and if it may not, declare the rendered name once as a named constant in boardengine. Update the file header of outsidesteps.go the same way. Then add the same exception to internal/boardengine/doc.go's '# Steps outside a run' paragraph, to internal/boardcli/doc.go lines 52-55, and to plugins/ly/skills/board/SKILL.md lines 149-152. Leave the hardener exemption and the step patterns as they are."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-template-discussion.md:123
    summary: The loom stencils and the burler review format still state without exception that a task session's write to a hub-wide config module is refused, which steers decisions, plans and reviews away from the sandbox writes this diff permits.
    fix: "Narrow the rule, in each of these lines, to a hub-wide config module of the run's own hub, or to any hub its own hub does not list in creel.sandbox_hubs, and say that a hub so listed takes the write from the run in that hub's prime worktree. The lines are contracts/stencils/loom/loom-template-discussion.md:123-125, contracts/stencils/loom/loom-template-plan.md:57, contracts/stencils/loom/loom-rubric-discussion-review.md:77-78, contracts/stencils/loom/loom-rubric-plan-review.md:82-84 and contracts/stencils/burler/burler-review-format.md:58. Keep every other clause of those rules unchanged."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/creelconfig/doc.go:16
    summary: "The Goal names `_tenter/` policy beside config and board, but no change builds it: a tented run reaches a sandbox hub, and the machine record of hubs the permit reads, only through tent grants the operator approves, and no repository text says so."
    fix: "Two choices for the parent. (a) Accept that `_tenter/` policy and the tent grants stay operator-side, as the change description argues, and record that acceptance. (b) Keep the Goal point by adding a sentence after the creel.sandbox_hubs paragraph of internal/creelconfig/doc.go. The sentence says a tented run of the owning hub reaches a sandbox hub's files, and the machine record of hubs under the per-user state directory, only once the owning hub's tent policy grants them and the operator approves it. Add the same sentence to docs/overview.md after line 1158."
  - id: F4
    severity: LOW
    class: decision
    origin: handler
    location: internal/sandboxhub/sandboxhub.go#RunMayWrite
    summary: A run of the owner can write a sandbox hub's creel.sandbox_hubs to list the owner, and that sandbox's runs can then write the owner's hub-wide config and create its tasks, so the refusal on the owner's own hub can be routed around through its sandbox.
    fix: "Two choices for the parent. (a) Accept it, since the guards stop a mistaken write and not a determined agent, as the sandboxhub package doc already states. (b) Close the loop. In internal/configcli/hubwide.go, have a write that passes only through the sandbox permit refuse the creel module, so a sandbox run cannot change a hub's sandbox or trust lists. hubWriteRefusal does not know the module today, so this needs the module name passed into the guard from configDirs.refuseHubWrite's callers."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sandboxhub/sandboxhub.go#RunMayWrite
    summary: The written hub is identified by its own Bolt shortname record alone and never checked against the machine record of hubs, so any hub on disk whose record reads a listed shortname, such as a second clone, is granted the writes, which contradicts the package doc's claim that a shortname resolves to one hub per machine.
    fix: "In RunMayWrite, once Permits reports true, resolve the target with hubregistry.Lookup(target) from the same per-user state directory recordedSandboxes opens. Permit only when filepath.Clean of the answer equals filepath.Clean(hubPath), and return Lookup's error as the check's error. Add a TestRunMayWrite row for a second, unrecorded hub whose Bolt record reads lyt and expect false. It is unverified whether the machine record stores hub paths in the same form the callers pass as Location.HubPath, symlinks included."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/boardengine/taskguard.go#refuseTaskCreation
    summary: When the sandbox check fails, both refusals embed the cause beside the way-forward clause, so the message carries two way-forward clauses and ends with one that does not fix the cause.
    fix: "In refuseTaskCreation's error branch, build the message as the refusal's opening, then the cause, then one trailing way forward. The way forward names resolving the cause above, or filing the follow-up as a note with `lym board upsert` and \"kind\":\"note\". In internal/configcli/hubwide.go:123, end the read-failure refusal the same way: resolve the cause above and re-run, or have the operator or the hub orch run the write from the prime worktree."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:428
    summary: The overview's module map has no row for the new internal/sandboxhub, and its internal/creelconfig row still lists only the trusted hubs and the Slack byte budget.
    fix: "In docs/overview.md, append to the internal/creelconfig/ row the shortnames of the hubs of the machine this hub owns as sandboxes. Add a row for internal/sandboxhub/ beside internal/hubregistry/ that reads, in substance, whether a run session of one hub may write another hub's hub-wide config or create tasks on its board, from the owning hub's creel.sandbox_hubs, over internal/hubregistry and the Bolt shortname record."
---

## Ground truths

The answer key is the Goal alone.
A hub lists the sandbox hubs it owns in its config.
That hub's runs may change the config, `_tenter/` policy and board of those hubs, and every other hub still refuses them.
The diff builds config and board through one decision in `internal/sandboxhub`, reached from `realHubWriteGuard` and from `boardcli.sessionOf`.
The list is read from the owner's base layer alone, `Dirs{Board}`, so no worktree, machine or local layer widens it.
The key is classified guard and closed to the local layer.

### [MEDIUM] Steps warning and its docs still state the old refusal

**Location:** `internal/boardengine/outsidesteps.go#outsideRunStepsWarning`

**Issue:** The warning, `internal/boardengine/doc.go` lines 513–520, `internal/boardcli/doc.go` lines 52–55 and the board skill lines 149–152 tell the reader that a run's session is refused hub-wide config writes and task creation on another hub, and that those steps must go to the operator or the orch.
`otherHubPattern` matches "sandbox hub", so the task this Goal targets gets that warning.
The change description says the warning was left as it was on purpose.
But it describes exactly the two refusals the diff lifts, so after the diff it is wrong.

### [MEDIUM] Stencils state the hub-wide config refusal without the sandbox exception

**Location:** `contracts/stencils/loom/loom-template-discussion.md:123`

**Issue:** Four loom stencils and the burler review format say a task session's write to a hub-wide config module is refused.
They tell discussions, plans and reviews to hand such a write to the orch or the operator.
A run of the owning hub that targets a listed sandbox hub is now allowed that write, so these texts would steer it away from what the Goal asks.

### [MEDIUM] `_tenter/` policy is left to operator-side grants with no repository text

**Location:** `internal/creelconfig/doc.go:16`

**Issue:** No lym code writes or guards `_tenter/`, so the change description is right that lym has nothing to lift.
Still, a tented run reaches the sandbox hub, and the machine record the permit reads, only through tent grants the operator approves.
Without those grants, the config and board permits are inert for a tented run as well.
Whether that meets the Goal's `_tenter/` point is the parent's call.

### [LOW] An owner run can route its own-hub refusal through a sandbox

**Location:** `internal/sandboxhub/sandboxhub.go#RunMayWrite`

**Issue:** A permitted owner run may write every key of a sandbox's `creel.yaml`, `creel.sandbox_hubs` included.
Listing the owner there gives the sandbox's runs the owner's hub-wide config and task creation, which the owner's own runs are refused.
The owner run can also file the task that starts such a sandbox run.
The package doc bounds the guard to mistaken writes, so this is a choice for the parent, not a defect.

### [LOW] Target hub identity is not checked against the machine record

**Location:** `internal/sandboxhub/sandboxhub.go#RunMayWrite`

**Issue:** `RunMayWrite` trusts the written hub's `.lym-shortname`.
`hubregistry.Lookup` refuses a duplicated shortname, but only on the owner side.
So a second hub on disk whose Bolt record reads `lyt` is writable too.

### [LOW] Read-failure refusals carry two way-forward clauses

**Location:** `internal/boardengine/taskguard.go#refuseTaskCreation`

**Issue:** The board refusal appends the cause after its own `way forward:` clause.
The config refusal puts the cause in the middle of its sentence.
In both, the cause from `hubregistry.Lookup` carries a way-forward clause of its own, so the message holds two.

### [LOW] Overview module map misses the new package and key

**Location:** `docs/overview.md:428`

**Issue:** The map has a row for every package beside `internal/hubregistry` and `internal/creelconfig`.
It has none for `internal/sandboxhub`, and the `creelconfig` row does not name `creel.sandbox_hubs`.

## Rejected

- Handler check, not raised: `TestRunMayWrite` builds Bolt directories by hand rather than through `hubforge`.
  It reads only the shortname record, `creel.yaml` and the machine record, as `internal/hubregistry`'s own tier0 tests do.
  `hubforge` clones every hub under the one shortname `tst`, so it cannot give two hubs distinct shortnames.
  No git hub is involved, so this is no hub fixture in PATTERN-test-isolation's sense.
- Handler check, not raised: the fixture in commit e26eb565c leaves the earlier `prime` rows of `TestDispatchLayers` checking what they did.
  Those rows pass no guard, so they never reach `IsPrimeWorktree`.
  `.git` stays a directory, and the new HEAD, objects and refs only let the new permitted row list the main worktree in-process through `dotgit`.
- Handler check, not raised: no test calls the real wiring, `boardcli.sessionOf` or `configcli.realHubWriteGuard`.
  Each is one line handing `sandboxhub.RunMayWrite` to a seam that tests drive with fakes.
  `TestRunMayWrite` drives `RunMayWrite` over files on disk, so the rubric's test-economy bar raises nothing here.

## Focus departures

None.
I drove every focus entry.
The remaining run-session refusals are the stored-record replace, park changes, queue moves, board serve and open, the worktree-layer `beam.autonomy_cells` guard and shellguard's read-only lym row.
Each applies on the run's own hub too, so the Goal's "on another hub" does not reach it.
The authority entry yields F4 and F5, the absence paths F6, the old-rule texts F1, F2 and F7, and the tests entry yields the rejected items above.
