```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the decision record's `## Goal`.

**Decisions** (the record has no `Added after Discussion` entries)

- **G1.** `scankit` keeps the module's files and their parsed form for the life of the test binary. It builds them once on first use, and every guard reads them without changing them.
- **G2.** The guards that read it call `t.Parallel`.
- **G3.** No guard's check changes.
- **G4.** Measure: two tier1 calls on each side with `--gate` naming a landing key, `cmd/lym` alone, figures in the change description.

**Per change**

- **C1.** `scankit.go`: the `moduleTree` cache, per-mode `File.AST` with `sync.Once`, the `SharedMode` constant, and the `collect`/`collectDir`/`fileSource` rewrite. Traces to G1.
- **C2.** `scankit_test.go`: `TestWalk_ModuleRootFilesAreSharedAcrossWalks` and the "file root" row. Forced by C1, as the tests of the new sharing and the `Lstat` root path.
- **C3.** `t.Parallel` added to every `cmd/lym` guard that walks through `scankit`. Traces to G2.
- **C4.** Guards moved from their own modes (`0`, `ImportsOnly`, `SkipObjectResolution`, `ParseComments|SkipObjectResolution`) onto `scankit.SharedMode`. Traces to G1: one parse can serve every guard only if they share a mode.
- **C5.** Detectors now take a parsed file and its file set instead of parsing bytes: `goLiteralHits`, `strictDecodeFindings`, `findLongLiteralSleep`, and `tierPurityFailures`' `fset` parameter. Their unit-test callers in `agentmessaging_test.go`, `tolerantrecords_test.go`, `tiersleepforms_test.go` and `tierpurity_test.go` change with them. Traces to G1; the test edits are forced by it.
- **C6.** `norecoverydeny_test.go` and `websterretiredsteps_test.go`: the raw `filepath.WalkDir` loops became `scankit.Walk`, and `moduleDirsWithPrefix` was added. Traces to G1 and G2.
- **C7.** `crosscompile_test.go`: `t.Parallel` on `TestCrossCompileLinux`. It traces to no goal point (finding 1).
- **C8.** The research `report.md` preamble and the `docs/research/README.md` index entry. Forced: `PATTERN-research-preamble` requires a change that acts on a study to update both.

**Per decision**

- **G1:** built by C1, C4, C5 and C6.
- **G2:** built by C3 and C6.
- **G3:** no separate change. It is a constraint on C4 to C6, which other lenses judge.
- **G4:** partly built. The figures are in `_lym/landing/summary.md`, but the call that produced them is never named (finding 2).

**Findings**

1. **LOW, scope.** `cmd/lym/crosscompile_test.go:35`: `TestCrossCompileLinux` gains `t.Parallel`, but it reads no cached file. It touches only `scankit.Root`. The Goal's change list licenses `t.Parallel` only for "the guards that read it". The Aim, cutting `cmd/lym`'s landing time, arguably covers this, and the summary declares it under Design decisions (`_lym/landing/summary.md:32-33`). No `Pattern-Departure:` trailer or ruling records it, so the parent should rule to keep it or revert it.

2. **LOW, scope.** `_lym/landing/summary.md:38-47`: G4 asks for two tier1 calls a side with `--gate` naming a landing key. The description never names that command, the tier or the gate key; it says only "the landing run of `cmd/lym`'s tests". `report.md:13-14` (diff 003) says "under a finalize call" but names no tier. From the description alone, nobody can confirm the measurement is the one G4 asks for. The fix is to name the exact command (tier, `--gate` key, package) in the Measurements section.

3. **LOW, scope.** Two guards still read the module outside the shared cache. At `cmd/lym/agentmessaging_test.go:68-88`, `testdataPromptRoots` walks all of `internal/` with `filepath.WalkDir` on every run, inside a guard that is now parallel. At `cmd/lym/tierpurity_test.go:137-150`, `gitexecRunFunctions` reads and parses `internal/gitexec` itself. G1 asks for the module's files to be read once through `scankit`. Both are small, but they are walks and parses the goal's "walks the tree 27 times" covers. The fix is to route them through `scankit.Walk`, or to say in the description why they stay.

Tool calls: none; everything needed was already in the inherited context. Throwaway repositories created: none.
