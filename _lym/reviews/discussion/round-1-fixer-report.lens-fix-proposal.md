```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged each of the reviewer's proposals that the fix carried out (F2, F3, F4, F5, F6, F7, F8, F9).

1. **MEDIUM.** The changed text is the D2 `internal/burlerengine` bullet ("first the run error … requirements unmet, which counts only under a fix fan") and the new D2 criterion's branch list.
   - Summary: the proposed precedence leaves out the catch-all run-error branch, so an extraction that follows it word for word drops a behaviour.
   - Evidence: in `concludeReview` (`internal/burlerengine/review.go`) and `concludeFix` (`fix.go`), any other non-nil run error falls to `default: return ReviewResult{}, fmt.Errorf("burler: shuttle run: %w", runErr)`. That branch returns an empty result with a wrapped error, and it is reached before the outcome is read.
   - The bullet names only the three classified booleans and then goes to the outcome. The criterion's row list ("seat not stopped over not started, … a failed fix gate") also has no row for the catch-all.
   - Nor does the criterion's own "the table reaches every branch of the function" hold for it.

2. **LOW.** The changed text is the new D2 criterion "`burlerengine`'s table holds a row for each branch of its precedence that broke before or guards a run's state:" followed by its list of every branch.
   - Summary: the sentence carries F4's broke-before-or-guards filter, but it then lists every branch. That claims each branch guards run state, which nothing in the record or the review shows.
   - Evidence: the review's F2 fix asks for "one row per branch above that broke before or guards a run's state". The fix turned that conditional into a closed list of seven rows.
   - "A half not done" returns the result with a nil error and writes nothing, so it is not shown to guard a run state.
   - Under the test-economy rule in `instruction-fix.md` ("A case gets a test or a row of its own only when it broke before or guards something critical"), the list may require rows the rule does not admit.

3. **LOW.** The changed text is the D4 `internal/loomcli` stencil-pins sentence ("its case becomes a step of the flow that holds the `smoke_prebootstrap` steps … enters again through `lym loom step`").
   - Summary: the reviewer's option (b) moves the case from a `FABRIC_SKIP_GIT` temp-dir call onto a real hub through the built binary, and that can break D4's git-call bound.
   - Evidence: the deleted test ran `gitkit.Git(t, records, "init")` and skipped the bootstrap commit through `FABRIC_SKIP_GIT`, which comes to about one git call. The new step drives a second `lym loom step` over a hub, and its pre-step runs `seedAndCommitBootstrap` at `internal/loomcli/arm.go:720` with a real commit.
   - That works against D4's "Bound: … no flow raises a package's cost baseline" and the D4 criterion "`loomcli`'s and `planglyph`'s `tier1` git calls from D6's figure after are not above their figures before".
   - The record does not say this step's cost is accounted for. It also does not say the step is unverified: no source shows that the folded flow's hub has a stencils directory the test can edit and that `lym loom step` reads.

No findings against F3, F6, F7, F8 or F9. The F3 tool facts match what the fixer read (`--no-carry` help text, `latest.host`, `latest.measured`, `latest.processes` in the envelope). F6 and F7 agree with `repo.go` and `delta.go`, F8 with `glyphchain_helper_test.go`, and F9 with D6.

Tool calls: none. Everything my lens needed was already in my context. I created no throwaway repositories.
