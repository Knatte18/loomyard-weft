```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the affected set I found:**

1. **`unrecordedOpenIssues` split into `unrecordedOpenIssues` and `unrecordedOpenIssuesOf`** (`internal/beamcli/dobbyintake.go:69-99`): covered.
   - The signature of `unrecordedOpenIssues` is unchanged.
   - Its one caller, the `List` closure of `hubIntakeDeps` (`dobbyintake.go:48`), needs no change.
   - The boardcli function of the same name (`internal/boardcli/intake.go:305`) is a separate symbol and is not affected.
   - The new function's only other caller is the new test.
   - It is reachable from a `main` package through `unrecordedOpenIssues`, so PATTERN-test-only-code holds.
   - Both doc comments state the contract on their own.
2. **New test `internal/beamcli/dobbyintake_realgithub_test.go`**: covered.
   - Package `beamcli` already has `testmain_test.go` with `tmuxkit.Main`, as PATTERN-test-isolation asks for a hubforge test.
   - The file's one test opens with `tiergate.Require(t, 4)`, as PATTERN-test-speed requires.
   - tier4 in `_bolt/_lym/config/gate.yaml:49-59` is `diff_only` and selects packages by their `tiergate.Require`, so no gate config changes.
   - No doc lists the tier4 test files, so none goes stale.
3. **New test `internal/hubissues/hubissues_realgithub_test.go`**: covered.
   - It is an external package test with the same tier rules, and the package's existing `testmain_test.go` serves it.
   - Its `github.NewClient(nil)` resolves no token and runs no `gh`. PATTERN-github-auth only governs token resolution and `gh` (`pattern/PATTERN-github-auth.md`, "Auth and gh"), and `TestReview_RealGitHub` has the same precedent.
4. **Research outcome in the `no-fake-other-modules.md` preamble and its `docs/research/README.md` entry**: covered.
   - PATTERN-research-preamble asks for the preamble and the index entry to change together. They do, with identical text.
   - Status stays `acted-on`, and the index entry does not open with a status word.
   - The same rule says "leaves the rest of the report as it was", so the `mail-board.md` rows at 132, 133, 172 and 173 rightly stay untouched. Each still describes its stand-in accurately: the `intakeHarness` closures remain, and the hubissues `httptest` servers remain.
   - Neither text names the tooling that wrote the change.
5. **Commit messages** (`18ca51b99`, `54a4a7683`): covered.
   - Neither carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.
   - The decision record asks for no bug fix, and no existing test is loosened.
6. **Declared PATTERN changes**: none are declared, so there is nothing to check.

**Findings:** none.

- I looked at the tier4 row of PATTERN-test-speed, which says a test "drives a lym verb against real GitHub". The new tests call package APIs, as the existing `TestReview_RealGitHub` already calls `prreview.Review`. The diff therefore does not make that row wrong, and I raise no finding.

**Tool calls:**
1. Read `pattern/PATTERN-github-auth.md`, checked for a beamcli `tmuxkit.Main`, and grepped for docs naming the real-GitHub tests. My context lacked the github-auth rule text and the beamcli test-main file, and needed to confirm that no doc lists tier4 test files.

I created no throwaway repository.
