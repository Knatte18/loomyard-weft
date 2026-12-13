---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-template-discussion.md:125
    summary: The agent-facing stencils still say a hub listed in creel.sandbox_hubs takes every hub-wide config write from the run, so a discussion, plan or review can hand a run a write of a sandbox's creel config that the guard now refuses.
    fix: "In each stencil that carries the sentence \"A hub so listed takes the write from the run in that hub's prime worktree.\" add, right after it, that the hub still refuses the run a write of its `creel` config, which the hub orch or the operator applies from the prime worktree. The stencils are contracts/stencils/loom/loom-template-discussion.md:125, contracts/stencils/loom/loom-template-plan.md:58, contracts/stencils/loom/loom-rubric-discussion-review.md:80, contracts/stencils/loom/loom-rubric-plan-review.md:86 and contracts/stencils/burler/burler-review-format.md. In the two rubrics, also make a Decision or card that has the run write a sandbox's `creel` config a finding, in the same bullet. Unverified: whether a stencil-rendering test pins these lines."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelconfig/template.yaml:5
    summary: The creel template comment, the creelconfig, boardcli and boardengine package docs, the board's steps warning and the board skill still state the sandbox grant as covering all hub-wide config, with no creel exception. The diff qualified the same grant in creelconfig's SandboxHubs field comment.
    fix: "Add the creel exception to each statement of the grant. In internal/creelconfig/template.yaml:5, make it \"this hub's run sessions may write their hub-wide config, bar creel.yaml, and create tasks on their boards\". Make the same change in internal/creelconfig/doc.go:17, internal/boardcli/doc.go:54, internal/boardengine/doc.go:516-517, the comments at internal/boardengine/outsidesteps.go:4 and :56, and plugins/ly/skills/board/SKILL.md:153. If the runtime warning string at internal/boardengine/outsidesteps.go:79 changes, update the two tests that assert it in the same commit: internal/boardengine/outsidesteps_test.go:116 and internal/boardengine/raddlefile_test.go:185."
---

### [MEDIUM] Stencils still tell agents a sandbox hub takes every hub-wide config write

**Location:** `contracts/stencils/loom/loom-template-discussion.md:125`, `contracts/stencils/loom/loom-template-plan.md:58`, `contracts/stencils/loom/loom-rubric-discussion-review.md:80`, `contracts/stencils/loom/loom-rubric-plan-review.md:86`, `contracts/stencils/burler/burler-review-format.md`

**Issue:** The diff makes `hubWriteRefusal` refuse a write of the `creel` module from a run that passes only through the sandbox permit (`internal/configcli/hubwide.go:88-91`).
The discussion and plan templates still say "A hub so listed takes the write from the run in that hub's prime worktree" for every hub-wide module.
The discussion and plan review rubrics and burler's review format say the same.
So a discussion or plan can decide that the run writes a sandbox's `creel.sandbox_hubs` or `creel.trusted_hubs`, and the reviews will not flag it.
The run's write is then refused at run time.
These are agent instructions, so they are part of what the behaviour change forces.

### [LOW] Docs, the creel template and the board's steps warning state the grant without the creel exception

**Location:** `internal/creelconfig/template.yaml:5`, `internal/creelconfig/doc.go:17`, `internal/boardcli/doc.go:54`, `internal/boardengine/doc.go:516-517`, `internal/boardengine/outsidesteps.go:4,56,79`, `plugins/ly/skills/board/SKILL.md:153`

**Issue:** The diff adds the creel exception to the `SandboxHubs` field comment in `internal/creelconfig/config.go`, to `internal/configcli/doc.go`, to the `sandboxhub` package doc and to `docs/overview.md`.
Several other statements of the same grant still say a run may write a listed hub's hub-wide config with no exception:
- the same package's `doc.go` and the template comment an operator reads;
- the board package docs, the board's runtime steps warning and the board skill.

## Rejected

- Scope finding (lens code-scope), reconcile `--layer default` passing an empty module and so writing a sandbox's `creel.yaml`: rejected.
  The goal asks to pass the module name into the guard from `configDirs.refuseHubWrite`'s callers. `reconcileDefaultLayer` is not one: it calls its guard directly.
  Its apply cannot set a value in creel.yaml. Creel registers no `OpenMaps` and no `SeedsFromPrime` (`internal/configreg/configreg.go:163`), no cross-module move targets creel, and an absent file is written as the header-only base. So the reconcile cannot add a hub to either list, which is the reach the goal closes.
- Missing `Root-Cause:` trailer (handler's consideration): not raised.
  The goal closes a known gap that a ruling accepted, which is hardening, not a bug fix. The rubric asks for the trailer only when the answer key asks to fix a bug.
- No test row showing the hub orch or operator writing creel from the prime (focus entry 4): not raised.
  The rubric counts a missing test for a single case as no finding. The creel branch sits inside the slug-carrying branch of `hubWriteRefusal`, so a slug-free name never reaches it. The code-correctness lens ran this case: an empty strand name in the prime passes.

Focus entries, each driven:
1. Guard coverage. `--set` and `--unset` reach the guard through `setModule`. The editor and the menu reach it through `editOne` (`menu.go:78`). Each passes the module on the default and machine layers, and creel has no machine layer.
   The preset checks the guard for every module before any write. Reconcile passes "" and cannot set a creel value.
   No writer outside `internal/configcli` writes a caller-chosen creel value: `hubreconcile` only runs template reconciles and reinterpretations.
2. Reconcile's empty module. The claims in the `hubWriteRefusal` comment and in the commit message hold for creel. See the first Rejected item.
3. Preset. The guard loop runs after the registry lookups, which panic before any write, and before the write loop. An empty preset is refused before both.
   The new row pins that no module is committed when the guard refuses the last one.
4. Tests. The new `TestDispatchLayers` creel row fails if `dispatch` hands the guard any name other than `creel`. It asserts `creel.trusted_hubs` and an unchanged file.
   The editor path for creel has no row of its own, and that is no finding under the rubric.
5. Statements of the grant: see F1 and F2.
