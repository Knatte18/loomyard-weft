---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/gatecli/farmroute.go:128
    summary: "farmBar's doc comment gives a false reason for the plain-worktree bar: a farm run ships the tree at request.root, and in a plain worktree that is the plain worktree's own root, not a worktree of the hub"
    fix: "In internal/gatecli/farmroute.go, cut the clause \"since a farm run ships the tree of a worktree of the hub\" from the farmBar doc comment, so the line reads \"Nor may it run in a plain git worktree of a hub's repository.\" Unverified: whether some other true reason exists. If the fixer finds one in the code, for example in the farm listener or in farmserve's handling of the lease request's Worktree, put that reason in the clause instead. The pre-existing comment at internal/gatecli/run.go:198 makes the same claim. It is outside the diff, so leave it alone unless the fixer finds the true reason."
    origin: handler
  - id: F2
    severity: LOW
    class: design
    location: internal/gatecli/test_integration_test.go:2560
    summary: "No test would catch a break of the plain: plainRoot != \"\" wiring in runTest (run.go:171): TestFarmBar sets plain by hand, and the plain-worktree flow test runs with the farm off"
    fix: "Extend an existing flow test rather than adding a new one. Use the plain-worktree flow at internal/gatecli/test_integration_test.go:2547-2582, or a farm-leaser flow in farmchoice_test.go or farmroute_integration_linux_test.go. Run a call in a plain worktree with the farm on and a stand-in leaser, and assert that the leaser gets no Request and that the tier's record shows it ran locally. Unverified: whether the passGate harness used at line 2560 can inject a farmLeaser into the call. It may run the call in a way that rules this out, in which case use the in-process path the farm-leaser tests use. Also unverified: that the extended test fails once line 171 is removed."
    origin: lens:code-tests
---

### [LOW] farmBar's doc comment gives a reason the code does not bear out

**Location:** `internal/gatecli/farmroute.go:128`

**Issue:** The new comment line says a plain worktree's call may not go to the farm "since a farm run ships the tree of a worktree of the hub."
The code disagrees.
`runFarm` builds `worktreeTree{root: e.request.root}` (`farmroute.go:246-248`).
In a plain worktree, `request.root` is `plainRoot` (`run.go:76-77`, `run.go:109`).
So a farm run from a plain worktree would ship the plain worktree's own tree.
The bar itself is what the board entry asks for.
Only the reason in its doc comment rests on a false premise.
The code-correctness and code-affected-set forks each named this as outside their lens.

### [LOW] The wiring from plainRoot to execution.plain has no test

**Location:** `internal/gatecli/test_integration_test.go:2560`

**Issue:** `TestFarmBar` pins the bar (`farmroute_test.go:48`), but it builds `execution` with `plain` set by hand (`farmroute_test.go:101`).
The one plain-worktree flow test (`test_integration_test.go:2547-2582`) runs with the farm off.
Dropping `plain: plainRoot != ""` at `run.go:171` would bring back the defect this task fixes, and every test would still pass.
The code-tests fork raised this at MEDIUM.
It is LOW here for three reasons:
- the board entry records the failure as unverified by a run;
- a break would mean deleting the one assignment, not a subtle change;
- the test it needs is an expensive flow test.

## Rejected

- The plain-worktree bar's message ("whose tier runs stay on this machine") as a circular reason beside neighbours that name causes: it tells the caller that the stay is a rule of the call's kind, which is enough for a line that prints only under `--host farm`. No finding.
- Bar order: a plain-worktree call with `--host local` hits "the call's host is local" first, and with an overlay or a checkout their reasons win. Every one of these is a non-empty bar, so placement is the same either way, and only `--host farm` prints a reason (`run.go:616`). No finding.
- Summary claim that a plain worktree "is inside a hub and holds slots of its own": `loadGate` returns `inHub` true for it (`gateload.go:54-61`), and `runTest` gives it the hub's pool (`run.go:178-179`). "Slots of its own" uses farmBar's sense, not inherited, so the claim holds.
- Merge danger, two-way with blast radius gatecli: the diff changes only where a tier run is placed. It changes no record or board format, no config meaning, deletes no data and pushes nothing outward. The call holds.
