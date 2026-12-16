---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

## Changes

Every finding was fixed as proposed.
Commits: F1 and F4 share `localpattern.go`, F2 and F3 share `patterntarget.go`, so each pair is one commit; F5 has a second commit for the self-check's titled-link gap.
F10 edits `_lym/landing/summary.md`, which is not committed, and `lym loom validate-description` passes.

- **F1, F4** (`internal/loomcli/localpattern.go`, `localpattern_test.go`):
  `applyLocalPattern`, `heddleStoreChanger` and the `changeStore` fake are gone.
  `declaredLocalPatternChanges` is the pure function the review names; `localPatternApplier` passes its result to `heddlecli.ChangeStoreAndRender`.
  It returns no change when the worktree commits a PATTERN overview and holds no `PATTERN.local.md` (F4).
  `TestDeclaredLocalPatternChanges` asserts the returned changes and the committed flag against literals.
  The review's row `EntryOfTheCommittedFormSavesNothing` became `CommittedFormAloneDeclaresNothing`, and `CommittedFormBesideTheLocalFormKeepsTheChanges` covers the committed flag with changes.
  Red-check: with the `local == nil` skip and `Remove: change.Text == ""` broken, `CommittedFormAloneDeclaresNothing` and `RemovedEntry` failed.
  Unverified, as the review says: no test drives the `errLocalPatternUnchanged` no-save path now.
- **F2** (`internal/heddleengine/*`, `internal/heddlecli/importpattern.go`, `verbs.go`):
  `patternFileTarget` is `PatternFileTarget` in every heddleengine file.
  `errNoCommittedPattern`, the `import-pattern` help and the `set` help build their text from `heddleengine.PatternFileTarget`.
- **F3** (`internal/heddleengine/patterntarget.go`, `patterntarget_test.go`):
  `ApplyPatternChanges` passes over an entry not aimed at `pattern-file` when the change removes or the store would pass it over, and refuses an add over it.
  `ImportPatternEntries` checks every slug before any `Set` and refuses with the same way forward.
  Rows: `RemovalLeavesAnEntryOfAnotherTarget`, `AddOverAnEntryOfAnotherTargetIsRefused` and the `ImportOverAnEntryOfAnotherTarget` subtest.
  Red-check: with both guards disabled, those three failed.
- **F5** (`internal/pattern/check.go`, `local.go`, `projection.go`, `local_test.go`):
  `committedEntriesIn` joins a wrapped entry with single spaces, reads the background from the path its link names, and rebases relative links in it.
  `bulletEnd` is extracted from `findBullet`; `entryLinkTailRe` captures the link target.
  Rows in `TestCommittedEntries`: `WrappedEntryIsJoined`, `MalformedEntryLine` and `BackgroundFollowsItsLinkAndItsRelativeLinksResolveFromTheAnchor`, which replace `ContinuedEntry`.
  Red-check: with the join and the rebase broken, the first and the third failed.
  A second commit keeps a link's title when it rebases; red-checked by reverting the regexp, which failed the same background row.
- **F6**: both darn fragments say the description gives the entry's new text for the operator to write with `lym heddle set` once the task has landed.
- **F7**: `raddleBoardContext`'s doc, `BoardContext`'s `LivePattern` line, the `pattern-cluster-unknown` refusal and `raddle-template-agent.md` name both PATTERN forms.
- **F8**: `PATTERN-heddle-instructions.md` names `import-pattern` and the landing write beside `set` and `remove`.
- **F9**: the `ImportPatternMovesTheCommittedEntries` subtest no longer compares the whole rendered text; it keeps the imported IDs, the file's existence, the git exclusion and the changed rule.
  Not red-checked: it only lost assertions, and the format is held by `TestPatternFileRender`.
  Unverified, as the review says: the subtest no longer fails when an import drops a topic or background; `TestPatternFileRender` and `TestCommittedEntries` hold that.
- **F10**: the sentence about the unrun tests is dropped from `_lym/landing/summary.md`.
- **F11**: the `overviewMarker` comment says "PATTERN's files".
- **F12**: `ChangeStoreAndRender`'s doc stands alone.

Gate: `lym gate test --guards` over `internal/loomcli`, `internal/heddleengine`, `internal/heddlecli`, `internal/pattern` and `internal/raddleparser` passed, 0 failed.
After the comment rewrites and the titled-link change, `internal/pattern` passed again under `--guards`; the other packages changed only comments after that run, and vet passed.
`lym loom lint-comments` reports ok.

## Self-check

Lens reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.
No fork returned without a report.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, F5 link titles: fixed with my own change, a second F5 commit that keeps a title when it rebases.
- fix-proposal, LOW, F5 reference-style links and a `PATTERN-<id>.md` link to an entry with no background: deferred; see below.
- fix-proposal, LOW, F4 skip trusts the rendered file: disputed, every fix worse.
- fix-proposal, LOW, F3 one clash aborts the whole landing write: disputed, every fix worse.

## Disputed

- F4 skip, from the fix-proposal lens, ground `every fix worse`.
  The only change that answers a store the file has not caught up with is to open the store for a committed-only worktree, which is the defect F4 names.
  A render that fails after a save is already returned as a warning to the writer (`internal/heddlecli/cli.go:192`), so the next save renders the file.
- F3 clash aborting the write, from the fix-proposal lens, ground `every fix worse`.
  Passing over an add that clashes would drop a declared entry with no notice, while the refusal reaches the orchestrator as a notice that names the way forward.
  Evidence: `internal/heddleengine/patterntarget.go` `ApplyPatternChanges`, `internal/loomcli/localpattern.go` `localPatternApplier`.

## Deferred

- fix-proposal lens, F5 reference-style links (`[x]: ../docs/a.md`) and a link to `PATTERN-<id>.md` whose entry has no background, which becomes an anchor that points nowhere.
  Reason: no background file in the repository uses a reference-style link, and the dangling anchor cannot be known from the files of one worktree.
  What would close it: the parent decides whether import-pattern must rewrite reference definitions too, and whether a link to an entry with no background drops its link.

## Rulings

None reached this round.
