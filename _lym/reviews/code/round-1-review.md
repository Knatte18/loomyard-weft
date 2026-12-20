---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/heddlecli/cli_integration_test.go#TestHeddleCLI
    summary: In flow RendersAcrossWorktreesAndAnchors, step RenderSeedsAndWritesThePrime's exclude assertion can no longer fail, because the pair reanchored at backend left /backend/<path> lines that hold each asserted /<path> plus newline as a substring
    fix: "In step RenderSeedsAndWritesThePrime of flow RendersAcrossWorktreesAndAnchors, replace the check `strings.Contains(string(exclude), \"/\"+excluded+\"\\n\")` with a whole-line match: split the exclude content on \"\\n\" and require, for each name in excludedPaths, a line whose strings.TrimSpace equals \"/\"+excluded. Keep the error text `exclude file lacks /%s after render`. Unverified: that the step then fails once render seeds no prime line; the fixer can confirm by reading that the stripped file holds no root-level /<path> line before the render, which stripExcludeLines in the step before guarantees."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/heddlecli/cli_integration_test.go#runFlow
    summary: A step that stops with Fatalf, as requireOK and requireRefusal do, ends the goroutine before runFlow's step-naming Fatalf runs, so the failure output never names the step
    fix: "In runFlow, add `t.Logf(\"step %s\", step.name)` before `step.run(t)`, so go test's failure output always shows the name of the last step started; keep the t.Failed check and its Fatalf. Do not turn the steps into t.Run subtests: that raises the package's subtest count above the merge base's, which the gate's test count refuses. Update runFlow's doc comment to say a failure output names the step through that log line."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The line saying both figures ran on the same Linux machine with the same test selection is not borne out; the after call ran on host septim, and the baseline record names no single host
    fix: "In _lym/landing/summary.md, delete the line `Both ran on the same Linux machine with the same test selection.`; keep the two lines before it, which state where each figure comes from."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/heddlecli/cli_integration_test.go#TestHeddleCLI
    summary: Flow EntryOverrideAndImportVerbs' comment says each step sets up the store and the override it asserts on, but EntryVerbs, OverrideVerbs and ImportPatternMovesTheCommittedEntries rely on the store and the absent override the steps before them left
    fix: "Replace the comment line `// Each step sets up the store and the override it asserts on.` above t.Run(\"EntryOverrideAndImportVerbs\") with `// A step that needs a store or override setting other than the one the steps before it left sets it up itself.`"
  - id: F5
    severity: NIT
    class: consistency
    origin: handler
    location: internal/heddlecli/cli_integration_test.go#TestHeddleCLI
    summary: Flow RendersAcrossWorktreesAndAnchors' comment ends with picking a worktree by name and leaves out its last step, which renders the prime and checks its exclude seeding
    fix: "Replace the comment line `// It then picks a worktree to render by name.` above t.Run(\"RendersAcrossWorktreesAndAnchors\") with `// It then picks a worktree to render by name, and last renders the prime with its exclude lines stripped.`"
---

### [BLOCKING] RenderSeedsAndWritesThePrime's exclude check is satisfied by the pair's lines

**Location:** `internal/heddlecli/cli_integration_test.go`, flow `RendersAcrossWorktreesAndAnchors`, step `RenderSeedsAndWritesThePrime`.

**Issue:** The flow reanchors its pair at `backend`.
`ReanchorPair` wires the junctions through `WireJunctionsWith`, which ends in `seedWarpExcludeLines` (`internal/fabricengine/junction.go:117`).
That writes `fabriccore.WarpExcludeLines("backend", …)`, `/backend/CLAUDE.local.md`, `/backend/AGENTS.override.md` and `/backend/.heddle` among them (`internal/fabriccore/excludelines.go:119-125`), each newline-terminated (`excludelines.go:84`), into the exclude file every worktree shares.
`stripExcludeLines` drops only lines that trim to `/<path>` exactly, so those lines stay.
The step asserts `strings.Contains(exclude, "/"+excluded+"\n")`, which each `/backend/<path>\n` line already satisfies.
A render that seeds no line for the prime now passes.
That drops a rule the deleted `RenderSeedsAndWritesThePrime` subtest checked, against the scope's point "Keep every rule the deleted tests checked".
It also makes commit 8d91ced's "Every rule the subtests checked is a step of a flow." and the change description's matching line untrue until it is fixed.
All three lenses raised this; it is kept once.

### [LOW] runFlow names no step when a step stops with Fatalf

**Location:** `internal/heddlecli/cli_integration_test.go#runFlow`.

**Issue:** `t.Fatalf` ends the goroutine through `runtime.Goexit`, so runFlow's own `Fatalf` naming the step runs only after an `Errorf`.
Most steps stop through `requireOK` or `requireRefusal`, which call `Fatalf`, and then the output carries only a file and line.
The flow still stops at the first failed step, as the scope asks.
The pilot's `spawnStepRunner` runs each step as a subtest, but here that would raise the subtest count over the merge base's, so the fix logs the step name instead.

### [LOW] The change description claims one machine for both figures

**Location:** `_lym/landing/summary.md`.

**Issue:** `lym gate report` shows the after tier-2 call (09:26:46, after tip 6d32c9e at 09:25:51) on host septim, which is not this machine (Neve), with 159 processes and 159 git calls.
The baseline's 283 counts carry CPU figures from both neve and septim and name no single host.
The 283 and 159 figures, the 1 top-level test and the 44% drop match the report and the ruling's call, so the Measure section and its added entry are met; only the same-machine sentence is unsupported.

### [LOW] Flow two's comment overstates what each step sets up

**Location:** `internal/heddlecli/cli_integration_test.go`, the comment above `t.Run("EntryOverrideAndImportVerbs", …)`.

**Issue:** `EntryVerbs` relies on the fresh store, `OverrideVerbs` relies on the override setting and override file being absent because no earlier step wrote them, and `ImportPatternMovesTheCommittedEntries` takes whatever store the conditional-entry step left.
None of them sets up the store and override it asserts on, as the comment says each step does.

### [NIT] Flow three's comment omits its last step

**Location:** `internal/heddlecli/cli_integration_test.go`, the comment above `t.Run("RendersAcrossWorktreesAndAnchors", …)`.

**Issue:** The comment lists the anchored render, every-worktree renders and the worktree choice, but not the closing prime render and its exclude-seeding check.

## Rejected

- code-affected-set's LOW on the `stripExcludeLines` doc comment: the diff does not change that comment, and its "so the prime is in the state of one that predates the list" still states what the helper does for the prime; the step comment the diff adds already says that anchor-prefixed lines survive.

## Focus verdicts

- Focus 1 (`RenderSeedsAndWritesThePrime`, `RenderChoosesAnExistingWorktree`): the first holds a defect (F1).
  The second's whole-file comparison still fails when a refused render seeds a prime line, its pair directory is already gone from the step before, and its no-agent-file check is live after `removeAgentFiles`; not a defect.
  The malformed override file, the setting left on and the pair's `../out` anchor record reach both steps, but neither assertion turns on them.
- Focus 2 (preconditions in all three flows): each other step's precondition holds, through a reset or because no earlier step touched it: an absent `heddle.json`, a clean Bolt checkout, no rendered file in the prime, the override absent, and fresh recorders. No other assertion passes on leftover state.
- Focus 3 (anchor from a reanchored pair): the rules the backend-anchored hub checked, rendering at the anchor and not the worktree root, and `show` reading `AGENTS.md` at the anchor, are still checked from the pair's anchor.
  The pair resolves its anchor through `lymcwd` from its records sibling's anchor marker, the way the prime does; not a defect.
- Focus 4 (runFlow): failure traceability after a `Fatalf` is F2.
  The cleanups registered in steps are safe to outlive them: the Bolt checkout is renamed back and the lock released before each step ends, and each cleanup's second rename or release fails harmlessly.
  When a `Fatalf` skips the explicit restore, no later step runs.
  No shared flow helper exists under `internal/testkit`; the pilot's runner is package-local.
- Focus 5 (comments and commit messages): F4 and F5; the file header and the `seedStore` doc are accurate; the every-rule claim falls with F1.
- Focus 6 (Measure and its ruling): the change description is present and states processes, git calls and top-level tests before and after; the after figure comes from the ruled call on 6d32c9e on the farm. Only F3 remains.
