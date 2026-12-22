```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed (F2–F5, F7–F12).

**1. MEDIUM: F9, `internal/fabriccli/remove.go` `reconcileForRemove` and the deletion of `fabriccore.RemoveOriginUnreachable`**
The proposal removes a function the plan requires, and moves its rule back into the CLI.
- `_lym/plan/13-fabriccore-anchor-remove-rules.md:19` lists `internal/fabriccore#RemoveOriginUnreachable`.
- Line 71 says it "holds `reconcileForRemove`'s rule that a remote not configured reads as unreachable".
- Line 79 asks for its rows in `TestRemoveVerdict`.
- `PATTERN-fabric-core` puts fabric verb rules "only in `fabriccore`". `remove.go` now decides `errors.Is(err, gitrepo.ErrRemoteNotConfigured)` means unreachable on its own.

The review's premise that the function is an identity holds. The choice is between keeping it, as the plan and PATTERN ask, and deleting it, which departs from card 13. The fixer should weigh that instead of fixing as proposed without noting it.

**2. LOW: F2, the two new `TestRemover` rows**
Two descriptions of `TestRemover` now omit what it pins.
- `internal/fabriccli/remove_test.go:1-3` lists the call order under the exemption, the teardown request and the settling, but not that a refused read stops the removal before the teardown.
- `docs/benchmarks/test-cut-landing-fabric.md:161` says "`TestRemover`, remaining rows: the gate exemption around the call order and the settling's wiring".

F3, F4, F5, F7, F8, F10, F11 and F12: I built no breaking case. For F8, `BisectEndSpent` is exactly `Spent >= FixAttempts` (`internal/landingcore/queue.go:293`), so the new expression equals the old one.

No throwaway repository was created.

Tool calls:
- grep of `queue.go` and the `func Test` lines in the two landingshed test files: my context lacked the culprit step's spent condition and the files' full test lists.
- `git diff` of `docs/research` from the merge base: my context lacked the inventory rows that F5's new sentence summarises.
- grep of `_lym/plan` and `_lym/discussion`: my context lacked whether a card requires the function F9 deletes.
