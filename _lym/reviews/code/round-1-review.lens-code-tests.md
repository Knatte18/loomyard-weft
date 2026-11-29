```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I name the test that would fail if it broke, or report none.

**Behaviours and the tests that pin them**
1. A repeat `OriginCodeTip` while neither ref moves answers from the kept reading: `TestOriginCodeTipAnswersUnmovedRefsWithoutReadingHistory`.
2. `OriginCodeTip` reads history again once the records branch tip moves: none.
3. `OriginCodeTip` reads history again once origin's code branch tip moves: none.
4. Kept readings stay apart per records root, code dir and slug: none. Each test builds its own fixture, so a key collision is never exercised.
5. A missing remote-tracking code branch reads as `Missing` through the new `originTip == ""` branch: none. No `TestOriginCodeTip` row removes the code branch's remote-tracking ref.
6. The `isAncestorOrEqual` result sets `Missing` after the refactor: `TestOriginCodeTip` rows `ATipOriginsCodeBranchHoldsIsNotMissing` and `ATipOriginsCodeBranchLacksIsMissing`.
7. A repeat `HeadContains` on an unmoved HEAD for the same sha answers from the kept answer: `TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory`.
8. `HeadContains` walks again after HEAD moves, or when asked for a different sha: none.
9. `HeadContains` keeps no answer when HEAD changes during the walk: none. This is a race and hard to pin, so I raise it only in passing.
10. `HeadContains` passes an unborn HEAD straight to the walk: none at the fabricengine level.
11. The `MessageFilter` drops commits on the first-parent walk: `TestReportReads` "first parent through a message filter".
12. `MessageFilter` with `Limit` on the full walk: `TestReportReads` "message filter with a limit".
13. `FirstParent` + `MessageFilter` + `Limit: 1`, the combination production uses, ending the walk at the newest match: none. No row anywhere combines `FirstParent` with `Limit`, and the grep for that combination found nothing.
14. `lastTransitionCommit` still returns the newest commit that marks the slug and skips later commits that don't: `TestOriginCodeTip` row `ALaterFabricCommitWithoutTheTransitionTrailerDoesNotMoveTheTip`.
15. `gitkit.RemoveLooseObject` is test support, exercised by both new tests.

**Findings**

- **MEDIUM**, design
  - Location: `internal/fabricengine/originreads.go:159`
  - Summary: Nothing tests that a kept code-tip reading is dropped once the records tip or origin's code tip moves. A cache that ignored `recordsTip` and `originTip` would pass every test. The new test reads twice with both refs unmoved, and `TestOriginCodeTip` reads once per fresh fixture.
  - Fix: add rows that read, move one ref (plant a new transition, or move origin's code branch) and read again, expecting the new tip or `Missing` value.
  - Evidence: `internal/fabricengine/codetip_integration_test.go:19-38` and `:65-88`.

- **MEDIUM**, design
  - Location: `internal/fabricengine/warpforward.go:85`
  - Summary: Nothing tests that a kept `HeadContains` answer is dropped once HEAD moves or a different sha is asked for. A cache keyed only on the worktree path would pass. In `internal/battencli/codetipsettle_test.go` and the pairteardown tests, `HeadContains` is faked.
  - Fix: add rows that ask, then commit (HEAD moves) or ask for another sha, and expect the true answer. Example: ask for a sha absent from HEAD, then commit it onto HEAD and expect true.
  - Evidence: `internal/fabricengine/codetip_integration_test.go:43-58`.

- **MEDIUM**, design
  - Location: `internal/gitrepo/historyreads.go`, the first-parent loop in `Log`.
  - Summary: The walk shape production uses, `FirstParent: true` with `MessageFilter` and `Limit: 1`, has no row. Neither does the claim in the `LogQuery.MessageFilter` doc and the `lastTransitionCommit` doc that the walk ends at the kept commit and reads no further back.
  - The table pairs `FirstParent` with the filter but no `Limit` (row at line 189), and pairs `Limit` with the filter only on the full walk (line 190).
  - Fix: add a `{FirstParent: true, MessageFilter: plainCommit, Limit: 1}` row expecting `[shaB]`. Also add a test proving the walk stops early: remove the object of a commit older than the match and expect no error.
  - Evidence: `internal/gitrepo/reportreads_integration_test.go:183-190`; `internal/fabricengine/handover.go:84-87`.

- **LOW**, design
  - Location: `internal/fabricengine/originreads.go:188`
  - Summary: The refactored path where origin has no remote-tracking ref for the code branch (`originTip == ""` reads as `Missing`) has no row in `TestOriginCodeTip`. A wrong value in the new empty-string handling would go unnoticed.
  - Evidence: `internal/fabricengine/codetip_integration_test.go:22-63`.

- **LOW**, design
  - Location: `internal/fabricengine/warpforward.go:79`
  - Summary: The `ErrNoCommits` pass-through of `fabricengine.HeadContains` has no row. A HEAD with no commits that returned an error instead of `(false, nil)` would pass every test.
  - Evidence: `internal/fabricengine/codetip_integration_test.go:43-58` is the only fabricengine `HeadContains` test.

**Tool calls**
1. Grepped the tests for any query combining `FirstParent` with `Limit`, and for fabricengine tests of the transition lookup. My context did not show whether such a row or test existed outside the files already read.
