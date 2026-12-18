---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/boardcli/verbs_test.go:1434
    summary: the unlisted-hub step asserts only that the error names the session, so it still passes if the profile guard admits the write, because the task-creation refusal that follows names the session too
    fix: "In the subtest `a run of a hub owning this hub as a sandbox sets a profile alone, bar one setting beam.autonomy`, change the first assertion (the upsert of `create` before creel.yaml is written) to require both `sandboxRun` and the substring `no orch of the entry's beam`, the refusal text that `refuseRunSettingsCaller` builds at internal/boardcli/runsettings.go:198. The task-creation refusal in internal/boardengine/taskguard.go:180 does not hold that substring. Update the t.Errorf message to name the substring. Unverified: that the test fails once `refuseSandboxProfile` wrongly returns nil for an unlisted hub. The fixer cannot run the gate, so this rests on reading the two refusal texts."
    origin: handler
  - id: F2
    severity: LOW
    class: consistency
    location: docs/overview.md:1287
    summary: the overview's two lists of the writes a sandbox owner's run sessions may make leave out the task profile the diff now admits, while internal/sandboxhub/doc.go lists it
    fix: "In docs/overview.md:1287, change `A hub's run sessions may write the hub-wide config of, create tasks on the board of, and pause, resume and revive the runs of,` so the list also names setting the profile of a task on the board of each listed hub. In the `internal/sandboxhub/` line of the tree at docs/overview.md:453, change `create tasks on its board` to `create tasks and set a task's profile on its board`."
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: consistency
    location: internal/boardengine/config.go:77
    summary: the Config.SandboxOwnerRun field doc now describes itself through another named symbol, Board.SandboxOwnerRun, which the self-contained comment rule forbids outside a package doc
    fix: "In internal/boardengine/config.go:77, replace `Such a run may create and promote tasks, and Board.SandboxOwnerRun answers it to a caller judging another write.` with `Such a run may create and promote tasks, and a caller judging another write may read the same report.` The package doc line at internal/boardengine/doc.go:441, which names both symbols, stays as it is."
    origin: handler
  - id: F4
    severity: NIT
    class: consistency
    location: internal/boardcli/runsettings.go:240
    summary: when the sandbox permit cannot be read, the refusal gives its cause after the way-forward clause and drops the cause's error chain, where the task-creation guard gives the cause first and then a way forward that says to resolve it
    fix: "In refuseSandboxProfile, replace the error-branch return with one that states the session, then the cause, then the way forward, matching internal/boardengine/taskguard.go:186-187. For example: `fmt.Errorf(\"a profile change is refused from the session %s: whether the session's hub owns this hub as a sandbox cannot be settled: %w; way forward: resolve the cause above, or the operator, the hub orch or the orch of the entry's beam makes the change\", strandName, err)`. Then drop the `refusal` argument from this branch only. The test does not reach this branch, so no assertion changes."
    origin: lens:code-correctness
---

The diff does what the board entry asks.
A non-orch run session may change a task's `profile` alone, on create and on a later upsert, when the board's sandbox permit admits it.
That permit is `sandboxhub.RunMayWrite`, which the task-creation guard already reads.
The permit refuses the session's own hub (`name.Shortname == target`) and any hub the owner's `creel.sandbox_hubs` does not list.
A profile with any recipe block whose `beam` module holds `autonomy` is refused, judged against the looked-up profile and not only its name.
Off a sandbox hub, the old refusal still covers every profile change.
A payload that also changes `run_settings` or `account` keeps the old refusal.
The beam-orch and triage paths are unchanged.
The commit needs no trailer.
The two-way door and the `board` blast radius in the change description fit the diff, since it changes no record format or config meaning.

### [LOW] The unlisted-hub assertion cannot tell the profile refusal from the task-creation refusal

**Location:** internal/boardcli/verbs_test.go:1434

**Issue:** Before the owner hub lists the sandbox, the test upserts a new task with `profile: plain` and checks only that the error names `sandboxRun`.
`prepareEntrySettings` runs before the store write, so today the profile refusal fires first.
If the profile guard wrongly admitted an unlisted hub, the board's task-creation guard would refuse the same write.
Its message, `the run session <name> cannot make "trial" a task`, also names the session, so the test would still pass.
The G3 refusal on an unlisted hub is therefore not pinned.

### [LOW] The overview's lists of sandbox writes leave out the task profile

**Location:** docs/overview.md:1287

**Issue:** `docs/overview.md:1287` lists what a hub's run sessions may write on each hub their `creel.sandbox_hubs` lists, and says every other hub refuses them those writes.
The `internal/sandboxhub/` entry at `docs/overview.md:453` gives the package's scope the same way.
Neither list names the task profile that the diff admits and adds to `internal/sandboxhub/doc.go:9`.

### [LOW] Config.SandboxOwnerRun's doc leans on Board.SandboxOwnerRun

**Location:** internal/boardengine/config.go:77

**Issue:** The changed field comment reads `Such a run may create and promote tasks, and Board.SandboxOwnerRun answers it to a caller judging another write.`
Under scribe's self-contained rule, a symbol's doc comment is never written in terms of another named symbol.
The relation belongs in the package doc, where `internal/boardengine/doc.go:441` already states it.

### [NIT] The permit-failure refusal puts its cause after the way forward

**Location:** internal/boardcli/runsettings.go:240

**Issue:** `fmt.Errorf("%w; whether the session's hub owns this hub as a sandbox cannot be settled: %v", refusal, err)` adds the cause after the existing `way forward:` clause, and formats the cause with `%v`.
The sibling guard in `internal/boardengine/taskguard.go:186-187` gives the cause first, wraps it with `%w`, and ends with a way forward that says to resolve the cause.
`PATTERN-refusal-way-forward` does not bind `boardcli`, so this is a consistency point and not a rule breach.

## Rejected

- code-affected-set, MEDIUM, `plugins/ly/skills/board/SKILL.md:154-155`: that sentence's exception applies to "those steps", meaning the cloning, hub-wide config and task-creation steps a task body names. Setting a profile is not one of them, so the sentence stays true, and the skill claims nothing about who may set a profile.
- code-scope, LOW, the admission also covers a note's profile: a sandbox-owner run may already create tasks with any admitted profile on that hub, and a note's profile reaches a run only through a task the same run may make. The guard admits nothing it does not already admit through a task.
- code-affected-set hint, profiles that set `beam.triage_*` keys: the board entry names `beam.autonomy` as the one key that stays refused, and the settlement table's `profile-triage-keys` row governs the orch's and the operator's steps, not a run session's board write. Refusing more would go beyond what the entry asks.
- Handler check, the hand-built owner hub in the new test: the owner is a Bolt directory holding a shortname record and a `creel.yaml`, registered in the per-binary state directory that `testmain.Main` redirects. This is the same stand-in `internal/tendercli/cli_test.go:673-702` uses for the same permit, and the test does not build a hub of its own beyond `TestCLI`'s existing fixture.
- Handler check, the empty clear: clearing the profile leaves the task on its recipe's default profile, the same state a sandbox run's new task without a profile gets, so it sets no profile and needs no `beam.autonomy` check.
- Handler check, an own-hub row in the new test: `sandboxhub`'s own permit tests cover the own-hub refusal, and the test-economy rule admits no extra row for a case that has never broken.
