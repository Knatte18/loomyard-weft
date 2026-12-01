---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The before figures come from the installed lym build (revision 9bcd3c373), not from a build of the merge base, since no second checkout may be made. git diff between that revision and the merge base lists no change under internal/loomcli, internal/loomengine, internal/fabricengine, internal/discussionparser, internal/gitexec or internal/fabriclayout; internal/gitrepo differs only in doc.go and the treestream files. The change description says so."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1 (`6dd7d0355`): `FirstParentPathCommits` and `FirstParentMessagesContaining` pass `--no-show-signature`.
  New subtest `TestFirstParentReads/ASignedCommitParsesUnderLogShowSignature` signs a commit with an ssh key.
  Red-checked without the flag: both reads returned the `No signature` line in place of or ahead of the SHA.
  The subtest needs `ssh-keygen` on `PATH` and fails without it.
- F2 (`145d2593c`): the pattern bullet says a local read also runs git in the two named cases.
- F3 (`_lym/landing/summary.md`): `lym loom validate-discussion` on this records branch, three alternating runs each.

  | Run | Before: wall / user + sys | After: wall / user + sys |
  |---|---|---|
  | 1 | 39.99 s / 39.35 + 7.58 s | 2.58 s / 0.86 + 0.40 s |
  | 2 | 62.65 s / 56.57 + 9.93 s | 4.58 s / 1.50 + 0.53 s |
  | 3 | 80.52 s / 71.24 + 12.73 s | 4.41 s / 1.37 + 0.49 s |

  The load average read 40 on 12 cores after the runs.
  The after binary was built from `9efc6ed7b` and removed afterwards.
- F4 (`e4235f013`): `TestAnchoredFileFirstParentHistory` asserts the committed versions over an edited working copy, then restores the file for the deletion step.
  Red-checked by making the history read return the working-tree bytes for the newest version: `["edited" "second" "first"]`.
- F5 (`9efc6ed7b`): `TestRecordHistoryCut` compares against literal histories and names the dropped entry in every row; `wantCut` is gone.
  Red-checked by dropping the cut version in `cutAtReplace` and the first version of the uncut history: every row failed.
- F6 (`_lym/landing/summary.md`): blast radius is `fabric`.
- The change description's `## Tests` bullets follow the F1, F4 and F5 test changes.
  `lym loom validate-description` passes after the last edit.

- Gate repair (`c92f39ea6`): the header of `internal/gitrepo/firstparentreads_integration_test.go` wrapped one sentence over two lines.
  It is now two sentences, one per line.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the change description's pattern bullet still read as the full set of reasons: fixed (with the next lens's finding).
- fix-consistency, LOW, the doc comment of `TestFirstParentReads` left out the signed repository: fixed (`cccc968ef`).
- fix-affected-set, LOW, the same pattern bullet: fixed.
- fix-proposal: no findings.

## Gate

`lym gate test --tier 0 --tier 1` over the diff scope: one failure,
`cmd/lym TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`, on `internal/gateslot.WithTestCacheOff` (`internal/gateslot/pool.go:545`).
This branch changes nothing under `internal/gateslot`, so the failure was left alone.
After the self-check comment edit only `TestFirstParentReads` was rerun, and it passed.
A later check refused one wrapped comment line before running any test.
Its repair changes a comment alone and was checked with `go vet -tags integration ./internal/gitrepo`.

## Seen outside the fix, not changed

- Other parsed `git log` or `show` calls pass no `--no-show-signature`:
  `internal/gitrepo/gitrepo.go:381`, `internal/fabricengine/index.go:181`, `landing.go:99`, `landingchain.go:168` and `remove.go:937`.
  Whether each parse breaks under `log.showSignature` is untested.
- With `log.follow=true`, `FirstParentPathCommits` also lists commits to the path's earlier name (one fork's throwaway-repository probe).
  `AnchoredFileFirstParentHistory` skips a commit where the path is absent.

## Slips

- The fixer ran `git -C _lym rev-list --first-parent --count HEAD`, a read-only git command against a `_lym` path, which its instructions forbid.
  Its result is the commit count in the change description.
- The fix-proposal fork created a throwaway repository at `.scratch/follow.QboudM`, where no repository may be created.
  Its `rm -rf` was denied, and the directory is still there.

## Disputed

None.

## Deferred

None.

## Rulings

None.
