```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches. Nothing outside the diff is left wrong, so this lens has no findings.

**Per change, the set found and whether it is covered:**

1. **`TestSandboxNew_DeploysInsideTenter` deleted.**
   - A search of the whole worktree outside `.lym`, `_lym` and `.scratch` finds no reference to the name. That covers docs, the redundancy report, `//testtiming:keep` lists and allowlists. Covered.
2. **`TestSandboxVerbs` now runs on Linux with `shuttle.tenting` on and a stub tenter on PATH, and no longer calls `t.Parallel`.**
   - `internal/hardencli/testmain_test.go:1-2` says only that it spawns git through its hub fixture, which is still true. Covered.
   - PATTERN-test-speed, "Tests run in parallel": the test touches process env, and the comment at `cli_integration_test.go:41` names that state. Covered.
   - PATTERN-test-speed, "No test skips by design": the `t.Skip` off Linux is gone, and the Linux and kernel-bound subtest is not generated where it does not apply (`cli_integration_test.go:97-120`). Covered.
   - Test count: the base has 2 top-level tests and 6 subtests; the tip has 1 top-level test and 7 subtests, so the count of 8 does not rise. Covered.
   - The measurement reports that name `TestSandboxVerbs` are dated snapshots and are exempt from staleness (`prose`'s exception for measurement reports):
     - `docs/research/speed/test-time-measure-2026-11-27/{calls.tsv:241,report.md:243}`
     - `docs/research/speed/test-time-remeasure-2026-12-06/{packages.tsv:44,calls.tsv:274,report.md:309}`
     - `docs/benchmarks/test-package-cost-ranking.md:71` (426/425, top-level tests 2)

     Covered.
3. **The refusal steps share one worktree, `other`, instead of the three pairs `darned`, `unseeded` and `rooted`.**
   - Nothing outside the file reads those slugs. Covered.
4. **New file-level helpers `writeSeed` and `writeStubTenter`.**
   - Only this file calls them, and they live in a `_test.go` file, as PATTERN-test-only-code requires. Covered.
5. **File header** (`cli_integration_test.go:1-2`): it says the file drives the sandbox verbs and builds a real sandbox hub of each layout, which is still true. Covered.
6. **Rubric items applied:**
   - Commit messages and departures: commit `5b54a696` carries no `Pattern-Departure:` and no `Loosened-Check:` trailer, and neither is needed. The deploy-count assertion was tightened (count plus where it runs), not loosened. Dropping `t.Parallel` removes no assertion.
   - Declared PATTERN changes: the directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`.
   - Stencil wording: the diff changes no stencil.
   - The repository's own rules: `pattern/PATTERN-cli-cobra.md:89` names `hardencli`'s production callees, which the diff does not change.

Throwaway repositories created: none.

Tool calls:
1. grep of the worktree for both test names, to find callers, docs and fixtures outside the manifest.
2. grep of `docs/benchmarks/`, `PATTERN.md`, `pattern/`, `gate.yaml` and `_lym/config` for `hardencli`, to find rule documents and cost records that describe the package.
