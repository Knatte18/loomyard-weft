```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's gate changes.

**List: function or branch, case run, verdict**

`formatFixerEdits` (`fixerformat.go`)
- `before.Tree` or `after.Tree` empty: returns false, touches nothing. Correct.
- `ChangedPaths` or `Status` fails: logged, returns false before any write. Correct.
- Fixer commits a file, card files are dirty and one file is untracked: the committed file gets its own commit through a path-limited `git commit -- files`, so the implementer's index is not taken in. Dirty files stay dirty. Correct.
- Deleted path, symlink, `testdata` file, unparsable file: `Format` passes over or notes them. Correct.
- Renamed path: both sides are listed, and the deleted side is skipped. Correct.
- File both committed by the fixer and dirty: treated as uncommitted. Correct.
- `CommitRewrite` returns an error, or `unlanded` with a nil error: **incorrect, F1**.
- A formatter program rewrites a file it was not given: **incorrect, F2**.
- A card file whose only uncommitted change is formatting: **incorrect, F3**.

`settledTree`
- `format` nil: one read, no formatting. Correct.
- `format` returns false: the first read stands. Correct, except in the F2 case where only an unasked file changed.
- `format` returns true: reads the identity again. If that read fails, the zero identity skips the guards, as a failed first read did before. Correct.

`fixAndRerun`
- Passing re-run, dead fixer, failed wait: formatting comes before `rewriteTreeIdentity`, so the re-run gets the formatted identity. Correct.
- Runner dies between formatting and the re-run: the record is still live, and the next call formats again with no further change. Correct.

`settleLiveFixer`
- Kit on, wait succeeded: formats, then judges the guards. The current run's `tree.json` is not refreshed: **incorrect, F4**.
- `ReportPath` empty, or kit off: no formatting. Correct.

`fixerOutcome.note`
- Done, re-run judged: correct.
- Dead: unchanged text. Correct.
- Done, re-run passes, but a guard line then fails the call: **incorrect, F5**.

`newCardFixer`
- `gate.format` true: closure set. False: nil. Correct.

`runTest`, `uncommitted`
- Clean tree: false. Dirty: true. Failed read or plain worktree: false, so the call judges the count. Correct.
- Re-run after a formatting commit: the refreshed `tree.json` supplies the dirty paths. Correct.

`leavesTestCounts`
- Other gate key, no cards, clean tree: false. Correct.
- Plan unreadable: logged, false. Correct.
- Card 1 of 2, uncommitted: true. The last card, or all cards: false. Correct.
- `plan.Cards` empty: `readCards` refuses the id first, so the index cannot panic. Correct.
- Batch call with a stray dirty file: it defers, but the Go-side batch gate refuses a dirty tree and then judges the committed one. Correct.

`checkTestCounts`, notice branch
- One deferred package: no finding, exit unchanged. Correct. The dirty tree opens no green record, so the deferred pass is not carried.

`TestCountNoticeLine`: counts and label are in the right order. Correct.

**Findings**

**F1. MEDIUM, design, `internal/gatecli/fixerformat.go:59`**
- **Summary:** A failed formatting commit leaves the rewritten files staged and dirty, and the call then fails, blaming the fixer.
- **Case:** The fixer commits `fixed_test.go` unformatted, `Format` rewrites it, and `git commit` fails, for example on a held `index.lock` or a missing identity.
- **Trace:** The code drops `unlanded` and only logs the error. It then returns true, so `settledTree` reads the file as dirty. `uncommittedOutsideCardWork` reports it as "the cold fixer left edits uncommitted", and the exit becomes 1 even when the re-run passed.
- **Contradicts:** The function's comment says a failed commit "formats or commits nothing". The change description says a formatting failure "never fails the call".
- **Evidence:** `CommitRewrite` documents that on `unlanded` "the caller puts the files back", and `Step.Run` does so (`internal/sourceformat/step.go`). Guard: `internal/gatecli/detachfixer.go:289` and `:320`.
- **Fix:** Restore the original bytes and unstage when `unlanded` is true, as `Step.putBack` does.

**F2. MEDIUM, design, `internal/gatecli/fixerformat.go:53`**
- **Summary:** Files a formatter changes without being asked are not put back.
- **Case:** On a Rust hub the fixer commits `src/lib.rs`. `rustfmt` also formats the out-of-line modules that file declares, so an untouched `src/other.rs` is rewritten. That `rustfmt` behaviour is from general knowledge; I did not run it.
- **Trace:** `Outcome.Rewritten` covers only requested files, so `other.rs` is neither committed nor restored. If a requested file was also rewritten, the second identity read shows `other.rs` dirty and the call fails, blaming the fixer. If none was, `settledTree` keeps the stale identity and the file stays dirty unnoticed, open to the card's commit.
- **Evidence:** `Step.Run` handles this case with `putBackUnasked` (`internal/sourceformat/step.go`). `rustfmtRuns` passes no option that limits it to the given files (`internal/sourceformat/rustfmt.go`).
- **Fix:** Put back source files that are dirty after formatting but were neither dirty before it nor in the request.

**F3. LOW, design, `internal/gatecli/fixerformat.go:53`**
- **Summary:** Formatting a dirty card file can make it equal to HEAD, and the call then fails as "the cold fixer committed or reverted the card's uncommitted work".
- **Case:** HEAD holds `var x = 1` and the card's uncommitted file holds `var x =1` as its only change. Formatting makes the path clean, and `cardWorkGone` lists it.
- **Evidence:** `internal/gatecli/detachfixer.go:337-347`, called at `:289` and `:202` with the identity read after formatting.
- **Fix:** Judge the card's lost work against the identity read before formatting.

**F4. LOW, design, `internal/gatecli/detachfixer.go:202`**
- **Summary:** `settleLiveFixer` may add a formatting commit but leaves the current run's `tree.json` at the identity from before it.
- **Case:** An earlier run's fixer has already finished when the new front reads the tree. The runner then commits formatting, and the gate runs over the new tree.
- **Trace:** `treeChanged` compares the old recorded tree with the new HEAD. While the run goes on, a repeated call is told the tree changed. Once it has ended, `joinable` refuses its undelivered result and the gate runs again.
- **Scope of the regression:** A fixer that commits during the wait already caused this. The diff extends it to a fixer that finished earlier.
- **Evidence:** `internal/gatecli/detachfront.go:432-449`. Only `fixAndRerun` calls `rewriteTreeIdentity` (`detachfixer.go:277`).
- **Fix:** Write the settled identity with `d.rewriteTreeIdentity` before the gate runs.

**F5. LOW, design, `internal/gatecli/detachfixer.go:46`**
- **Summary:** The line "the run above decides the result" is false when the re-run passes and a fixer-tree guard then sets the exit to 1.
- **Case:** The fixer leaves `fixed.go` uncommitted outside the card's work and the re-run exits 0. The reply says the passing run decides, and the call exits 1.
- **Evidence:** `internal/gatecli/detachfixer.go:288-291`.
- **Fix:** Say only that the reply is older than the run above and does not describe it.

**Tool calls**
1. Read `internal/sourceformat/rustfmt.go` and searched that package for unasked rewrites: my context lacked which files the Rust formatter is told to touch.
2. Read `runRequest`, `openGreen`, `joinable` and `treeChanged`: my context lacked how a run consumes `tree.json` and whether a deferred pass is carried.

I created no throwaway repository.
