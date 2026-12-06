```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point or an `Added after Discussion` entry, and each decision to the changes that build it.

**Per change → decision**

- **C1** builds G1, the source key for the `lym` build. It covers `internal/gaterun/sourcekey.go` (new), the index in `internal/gaterun/prebuild.go` (`storedBySource`, `indexSource`, `sourceKey`), the `LymBuild` struct, the `Stamp` field in `attempt.go` and `gaterun/doc.go`.
  - The `LymBuild` struct replaces the eight positional parameters. Adding `Stamp` forced a signature change at every caller (`attempt.go:107`, `copies.go:68`, `tierrun.go:746`), so this counts as forced, not unrequested scope.
- **C2** builds G1 on the farm path: `internal/farmserve/runner.go:208` sets `attempt.Stamp`. Farm calls are tier calls over packages that use the binary, so they fall under G1.
- **C3** builds G1 on the gate-call side, where the stamp is fed to the prebuild:
  - `gatecli/cli.go` adds `lymStamp`.
  - `starttree.go` adds `lymStamp()` and `lymBuild()`.
  - `run.go:133-135` sets the stamp.
  - `copies.go` and `tierrun.go` call `lymBuild`.
- **C4** builds G2, reading `git status` once:
  - `starttree.go` adds `readStartTree`.
  - `green.go` changes `openGreen` to take a `startTree` and turns `stillGreen` into `stillOnTree`.
  - `detachrun.go` adds `frontTree` to the context and reads `tree.json`.
  - `cli.go` adds `frontTree`.
  - `run.go:130` uses the start tree.
  - `gatecli/doc.go` states the bound on an edit made during a run.
- **C5** is the tests. Some build their decision directly and some are forced by a traced change:
  - `prebuild_integration_test.go` and `prebuild_test.go` StoredBySource build G1.
  - The `test_integration_test.go:1478` filter is forced by C1/C3, because the stand-in now records a `go env` run.
  - The new `green_integration_test.go` subtest builds G2.
  - The edits to `green_integration_test.go:44` and `farmroute_integration_linux_test.go:360` are forced by C4's new `openGreen` signature.
- **C6** is the research report preamble and the `docs/research/README.md` index entry. They are forced by `PATTERN-research-preamble`, since a change that acts on a study updates both. They also state A1 (the vet stays).

**Per decision → changes**

- **G1**, key the `lym` build by its source: C1, C2, C3 and part of C5. Built.
- **G2**, read the two `git status` runs once: C4 and part of C5. Built for the two runs the report measured, the one before and the one after the run (`report.md:124`, `:129`).
- **G3**, the repeated `go vet`: dropped by A1. No change builds it, which is correct.
- **G4**, measure before and after, two runs each: amended by A2. It belongs to the change description, not the diff, and nothing in the diff conflicts with it.
- **G5**, the measurement calls the orch granted: process only, with no code counterpart.
- **A1**, the gate keeps the `go vet`: the diff leaves the vet alone, and C6 states that it stays. Honoured.
- **A2**, no after figures: the research report and index state no after figure. Honoured.

No change traces to no decision, and no decision is left unbuilt.

**Findings**

1. **LOW · consistency** · `docs/research/README.md:453` and `docs/research/speed/test-time-remeasure-2026-12-06/report.md:9`
   - **Summary:** the outcome says "a call reads `git status` once", which is false for a farm-routed call.
   - **Evidence:** `worktreeTree.Identity()` still runs `HasUncommittedChanges` (`internal/gatecli/farmattempt.go:112-122`, called at `:485`). That `git status --porcelain` runs on top of `readStartTree`'s `DirtyPaths` (`internal/gatecli/starttree.go:35`). G2 named only the two measured runs, so G2 itself is built.
   - **Fix:** limit the outcome text to calls that run locally, or name the farm's extra read.

Out of my lens, one sentence: the farm half of G1 (`runner.go:208`) likely never reuses a build, because each farm run's tree path is random (`farmserve/ramroot.go:137-154`) and `go env`'s `GOMOD` path enters the key. That belongs to code-correctness.

No tool calls made. No throwaway repositories created.
