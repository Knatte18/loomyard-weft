```yaml
lens: fix-consistency
outcome: reported
```

My lens was fix-consistency: whether the fixed text still agrees with the decisions, criteria and cross-references around it. I found three LOW findings.

- **LOW — D5 "Deleted" bullet 2 (the assertion that re-checks a lower package's own answer) and the "Review: D5" criterion.**
  - Summary: D2's Bound and its Peer stay-here bullet now keep any `gatecli` step whose `farmcore` case has no `farmcore` row, but D5's deletion rule was not given the same limit.
  - Evidence: a reader of D5 alone still deletes any re-check of a `lymnet/farmcore` rule. The "Review: D5" criterion still accepts "a lower package's own answer" as a reason for any deletion. Neither carries the new D2 sentence: "A `gatecli` step or subtest whose `farmcore` case no `farmcore` row holds stays as it is". This is the twin of F3's fix, left unchanged.

- **LOW — "Auto-mode assumptions" line of the decision record.**
  - Summary: the line still calls the peer-link and own-user merge an auto-pick, but D4 now settles it from the code.
  - Evidence: the line reads "D4's merge of the peer-link and own-user flows were auto-picks; the question ledger gives each". The changed D4 settles the merge by the shared `newFarmRig`, and ledger Q3 now reads "settled in round 1". The line was left stale.

- **LOW — support log, Turn 2 entry "walkthrough (LOW): the `farmcore` bar-to-cause translation was left untabled. Fixed: it joins the farm fallback rows in `gatecli`."**
  - Summary: round 1 reverses this fix, but the Turn 2 line still says "Fixed" with no pointer to the reversal.
  - Evidence: the decision record's D2 no longer has that table, and the Round 1 entry's F1 line says nothing about the Turn 2 item. The Turn 2 line "Fixed: D2 keeps farm rules in `gatecli` as unexported pure helpers" has the same problem, since D2 no longer extracts farm helpers. These lines are historical, so this is minor.

Checked and consistent:
- D1 and "Review: D7" match the new D7 text.
- The D2 acceptance criterion matches D2 now that its farm half is gone.
- D4's farm bullet matches D2's scripted-table paragraph.
- D6's fold-card rule matches D6's per-package deletion card.
- The "Notes for the plan writer" still match D7's before-cost call.
- D4's claim that the listener life cycle is `//lym:only finalize`-marked holds: `TestFarmListenerLifeCycle` at `internal/gatecli/farmrun_integration_linux_test.go:554-555` carries the marker.

I created no throwaway repository.

Tool calls:
1. A grep for the markers on the listener tests, because my context did not show whether `TestFarmListenerLifeCycle` carries `//lym:only finalize`, which the changed D4 farm bullet relies on.
