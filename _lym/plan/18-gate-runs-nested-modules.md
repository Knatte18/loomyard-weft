# Card 18 — gate-runs-nested-modules

**Create:**
- `plan:internal/gatecli#nestedAllTargets` -> `const nestedAllTargets = "./..."`
- `plan:internal/gatecli#nestedModuleDirs` -> `func nestedModuleDirs(cfg gateslot.Config, root string, stderr io.Writer) map[string][]string`
- `plan:internal/gatecli#splitNestedTargets` -> `func splitNestedTargets(root, tierDir string, nested, targets []string) (own []string, modules []moduleTargets)`

**Edit:**
- `internal/gatecli#scope`
- `internal/gatecli#runTest`
- `internal/gatecli#scopeInvocations`
- `internal/gatecli#withRerootedTargets`
- `internal/gatecli#TestPlanTierRuns`
- `internal/gatecli#TestGateTest_ScopeFlows`
- `internal/gatecli/doc.go`

**After:**
- `17-nested-modules-in-impactset`

**Intent:** Make a tier that runs whole run every nested module the root builds with, and make an explicit target reach a package of one.

`nestedModuleDirs` maps each declared tier's `dir` to the worktree-relative directories `impactset.NestedModules` gives for it,
and is empty under a scoper without Go's extras.
A `go.mod` that does not parse maps to none: a line on stderr says the tier runs its own module alone and why,
and the tier's own `go` command then reports the broken file.
`runTest` computes the map once and sets it on the scope, as the new field `nested`.

`scopeInvocations` uses it in two forms, for a command that takes targets:

- A whole run makes the tier's own invocation, then one over `nestedAllTargets` in each nested module's directory.
  This holds for `--all`, a fallback, a `carry: false` tier and every tier a gate key runs whole.
- Explicit targets with no `-C` are split by `splitNestedTargets`.
  A target that lies at or under a nested module's directory, spelled from the worktree root, from the tier's `dir` or as an absolute path,
  goes to an invocation in that module's directory, spelled relative to it, a trailing `/...` kept.
  The rest stay in the tier's own invocation, which is left out when nothing is left for it.

`withRerootedTargets` rewrites the targets an invocation holds, not the call's whole list, so a split invocation keeps its share.
A wildcard typed above a nested module, such as `./...`, still holds no package of it, as `go` reads it;
the package doc states that, the two forms above, and that the guard step, `//lym:only` and `--guards` read the root module alone.
It also states that a tier run stops at its first failing invocation,
so a failure in the root module leaves the nested ones unrun until it is fixed and the call is run again.

Tests:

- `TestPlanTierRuns`, `tier0`, gains rows:
  a whole tier with a nested module; a tier in another `dir` with none; a command with no target placeholder, which runs once;
  targets in both modules; a target in the nested module alone; its `/...` and absolute forms; and a narrowed share, which adds nothing.
  They add under 1 second to one `tier0` run.
- `TestGateTest_ScopeFlows`, `tier1`, gains a step that commits a replace of `./nested` to the prime.
  A call with no target on the prime, which runs whole, runs `./...` in the root and in `nested`;
  a call with no target in the pair, after an edit of `nested/n.go`, runs that package in `nested` and then the guard step;
  and `./lib ./nested` runs `./lib` in the root and `.` in `nested`, each checked by its arguments and working directory.
  The two targets together show that each invocation keeps its own share past `withRerootedTargets`.

**ImpactSummary:** Whole runs of a repository whose root go.mod replaces a path inside it gain one invocation per nested module; every other hub plans the same runs.
