```yaml
lens: code-affected-set
outcome: reported
```

Per change, what it reaches and whether that stays correct:

- **`recordsRepo` rewritten to use one `git fast-import` stream** (`forkaudit_integration_test.go:828-867`)
  - Callers:
    - `TestForkauditTraceCrossCheck` (line 1077) uses the local, origin and archive ref kinds.
    - `TestForkauditPlanSection` (lines 1126-1134) uses local runs with `planCards`.
  - Ref names: the script looks up `refs/heads/<run>-weft`, `refs/remotes/origin/<run>-weft` and `refs/tags/archive/<run>/*` (`forkaudit.sh:320-329`). The builder writes exactly these refs, with the suffix read through `recordsSuffix`.
  - Files: the script reads paths with `git log -S` / `git show <commit>:$STATE_PATH` and lists plan cards with `ls-tree` (`forkaudit.sh:344-346, 411-429`). The builder writes the same paths, `.lym/webster/state.json` and `.lym/plan/<name>`, using `path.Join`.
  - Committer identity and date: the script reads neither. Covered.
  - Repository rules:
    - The `execkit` package doc says git takes no command from the kit, so `exec.Command("git", …)` is the required form.
    - `testmain_test.go` sets the hermetic git environment for the whole process, so the import inherits it (PATTERN-test-isolation).
    - PATTERN-gitrepo-client-boundary governs lym's own git children, not test fixtures, and other test files use `exec.Command("git", …)` too.
    - Covered.
- **New helper `auditReport`**: callers are `TestForkauditReport`, `TestForkauditTraceCrossCheck` (twice) and `TestForkauditPlanSection`. It asserts the same exit code, stdout and `--out` read as the code it replaces. Covered.
- **`reportRow` renamed to `reportStep`; `traceRow` loses `missingRecords` and `wantCrossChecked`**: a search across `.go`, `.md` and `.yaml` outside `_lym`/`.lym` finds them only in this test file. Covered.
- **Comment on `mainForks` changed**: its only caller is the report flow. Covered.
- **Test names and test count**: still 4 top-level tests, with one `t.Run` loop each in the Report and Trace tests, as before.
  - `docs/research/speed/test-time-measure-2026-11-27/report.md`, `docs/research/gate/septim-gate-measure.md` and `docs/benchmarks/test-package-cost-ranking.md:75` name these tests or the package's figures.
  - All three are measurement reports, which the prose rule exempts from going stale. Not forced.
- **Commit messages**:
  - `4d6110a7e`: "four git calls on a detached main" matches that commit's builder (checkout `--detach`, add, commit, update-ref). "Only test files change" holds.
  - `e7f0057c3`: "four git calls" describes the builder before it, and "one git fast-import stream … after one git init" matches the code. The missing-records check does run in the test body, and the subtest count is unchanged.
  - Neither commit carries a `Pattern-Departure:` trailer, and none is needed.
- **Declared PATTERN changes**: the directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`. Covered.
- **Stencil wording**: the diff changes no stencil. Not applicable.

Findings: none.

Tool calls:
1. Searched the test file for `recordsRepo`/`planCards` callers, and the repo docs and code for the renamed types and the two test names. My context had the definitions but not every call site or doc reference.
2. Ran `git show 4d6110a7e` on the `recordsRepo` hunk and searched `docs/` for forkaudit. This checked the first commit's message against its own intermediate code, which the combined diff does not show.

I created no throwaway repository.
