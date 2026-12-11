# Reply 1

## Fixed

- `caller-uncovered/1-drop-slack-operator-only`: card 1's Delete list now names `internal/slackcli#steppedClock.Now` and `internal/slackcli#steppedClock.After`, the members whose bodies hold the references at `hook_test.go` lines 186 and 188.
- `dependency-undeclared/16-glossary-docs-pattern`: card 16's **After:** now lists `1-drop-slack-operator-only`.
- `doc-go-unlisted/1-drop-slack-operator-only`: card 1 lists `internal/creelengine/doc.go` under **Uses:**. The doc says nothing about the turn-reply mark or `RecordsRead`.

The last `validate-plan --lens-review` run showed none of these three findings.

## Left

- `caller-uncovered/5-decide-takes-a-reading`: `internal/slackcli/wiring.go` still references `stopclass.Decide` at lines 156 and 567.
  Card 1 removes both sites: line 156 is in `wireProduction` and line 567 is in `orchAutonomous`, which it deletes.
  The validator reads the unchanged worktree, so it counts both as card 5 callers.
  I tried each way forward on card 5:
  - Listing the file under **Uses:** or listing the two glyphs there left the finding in place.
  - Listing the file under **Edit:** made two new findings: `delete-before-reference/1-drop-slack-operator-only` and `doc-go-unlisted/5-decide-takes-a-reading` for `internal/slackcli/doc.go`.
  I reverted all of it, so card 5 is as it was.
  The fix is a plan decision that changes a card's scope or order. Either card 5 takes over the two `slackcli` sites and card 1's delete of `ActionSlackOperatorOnly` moves after card 5, or the validator's handling of an earlier card's removal of a caller changes.
- The lens review record `lens-review.md` is untouched. I did not check whether it is complete.
