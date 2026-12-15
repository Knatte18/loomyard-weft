# Reply 1

`lym loom validate-plan --lens-review` now returns `ok: true`. Only informational `create-new-unit` findings remain.

Fixed:
- Cards 3 and 4 were missing `ImpactSummary:`. I added one to each.
- Card 7 re-signs `scheduler.request`, and `answerLog.ask` in `scheduler_test.go` calls it. I added `internal/farmserve#answerLog.ask` under Edit.
- Card 8's Intent names card 7. I added `7-farm-server-policy` under After.
- `doc.go` coverage, listed under Extends in each case: `internal/lymdirs/doc.go` (card 1), `internal/shellguard/doc.go` (card 4), `internal/farmcore/doc.go` (card 6), `internal/farmlisten/doc.go` (card 8), and `internal/gatecli/doc.go` plus `internal/farmcore/doc.go` (card 9).
  - Card 4's shellguard entry went under its existing Edit list instead, because that list sat directly above where I inserted.

Left: nothing.
The lens review record `lens-review.md` was not touched, and I did not check whether it is complete.
