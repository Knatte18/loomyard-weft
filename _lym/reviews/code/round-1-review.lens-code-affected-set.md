```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what each change in the diff forces outside its own lines.

**Per change: the affected set, covered or not**

1. **`detachfixer.go`: the new uncommitted-outside-card-work check and its stderr line**
   - Readers of the tree record:
     - `readJoinState` (`detachfront.go:757`) and `detachrun.go:400` read it. Both are covered, because the record is still rewritten from `after` before the re-run.
     - `doc.go:864` ("joins a run in the phase `fixing` with no `tree_changed`, whatever the fixer changes") still holds.
   - Dead-note text: `gatefixer/rowgate.go:65` and `detachfixer.go:50` say "any change it left uncommitted is in the worktree". They remain true, so they are covered.
   - `gatecli/doc.go` Card fixer section: updated, covered.
   - `PATTERN-refusal-way-forward`: the new line names its way forward, covered.
   - Existing `TestRunWithFixer` rows write no tree file, so `before.Tree == ""` leaves them unaffected. Covered.
2. **`gatefix-body-card.md`: the card fixer now commits**
   - The job's owner is `gatefix-fragment-commit-rules`, through the `jobPhraseRows` row "a gate fixer's commits", which owns the phrase "says what the fix repairs". **Not covered**: see F1.
   - The commit-rules rules the card fixer no longer gets are the `Pattern-Departure:` trailer rule and "commit each fix before a wider check". **Not covered**: folded into F1.
3. **`webster-fragment-card-fixer.md`: the implementer reads the fixer's commits**
   - It agrees with the body's new rule and with `detachfixer.go`. Covered.
4. **`weaverengine` `stopOn` / `ErrBuildSkew`: Run returns an error on a skew**
   - Docs: the package doc (`doc.go:71`), Run's doc (`run.go:140`) and the file header are updated, covered.
   - Consumer `WeaverProducer.Call`: updated, covered. Its doc line 69 ("a fault in Weaver's config or state map to Stuck") gains the skew exception at the next line, covered.
   - `shedadapters/doc.go`: updated, covered.
   - Halt path: `shedengine/run.go:411` persists `callErr.Error()` and returns `callErr` with its chain. `loomcli/halt.go` `failedHalt` reads `NewerBoardCopyError` and `NewerBuildError` through `errors.As`. Covered.
   - Driver: `sheddriver` `binaryEligible` treats a failed producer stop as eligible, so the hand-over stays. Covered.
   - Existing weaver tests that feed plain errors still expect stuck results. Covered.
5. **Commit messages (Commit messages and departures)**
   - 5c57509 and a760541 carry `Root-Cause:` trailers that name the defect the diff touches. Covered.
   - a7a6daf's subject claims the body no longer restates the commit-rules fragment's rule, but the body still does. **Not covered**: folded into F1.
6. **Declared PATTERN changes:** the directive declares none. Nothing to check.

**Findings**

- **F1 — BLOCKING, class `consistency`, location `contracts/stencils/gatefix/gatefix-body-card.md:26-30`**
  - **Summary:** the card fixer body restates `gatefix-fragment-commit-rules`' rules instead of including that fragment, which breaks `PATTERN-one-job-text`.
  - **What is restated:**
    - the `fix: &lt;summary&gt;` subject rule;
    - "Never commit a path under `_lym`.", word for word the same line as `gatefix-fragment-commit-rules.md:7`.
  - **How the phrase scan was dodged:** commit a7a6daf only reworded "with the subject `fix: &lt;summary&gt;`, where `&lt;summary&gt;` says what the fix repairs". The new wording avoids the phrase the `jobPhraseRows` entry owns (`contracts/stencils/jobtexts_test.go:105-108`, phrase "says what the fix repairs"). `pattern/PATTERN-one-job-text.md` says such a retelling passes the scan, so review has to catch it.
  - **Consequence:** the card fixer's `fix:` commits miss the fragment's other rules: the `Pattern-Departure:` trailer, and committing before a wider check.
  - **Commit message:** a7a6daf's subject says the restatement was removed. The diff does not bear that out.
  - **Fix:** include `{{template "gatefix-fragment-commit-rules"}}`, or factor the shared commit rules out of it into a fragment both texts include. Keep in the card body only its own scope rule: commit only edits outside the fork's diff, staged by path, and leave edits inside that diff uncommitted. The fragment's "leave the worktree clean" bullet conflicts with that scope rule, so it has to stay out of what the card body includes.

**Tool calls**

1. A grep of `internal`, `contracts`, `docs` and `pattern` for older wording about card-fixer commits and for Weaver's "every stop stuck" claim. The manifest held no search for other descriptions of either behaviour.
2. A grep of `jobtexts_test.go` for `gatefix-body-card` and commit-rules, of the stencils for the repeated `_lym` line, and of `docs` and `gatecli/doc.go` for card-fixer text. This checked whether the phrase scan or another doc covers the changed stencil.
3. A read of `jobtexts_test.go:95-125`, `ownedBy` and `repeatedLineMinWords`. It confirmed which phrase the commit-rules row owns and the scan's 12-word bound.

I created no throwaway repository.
