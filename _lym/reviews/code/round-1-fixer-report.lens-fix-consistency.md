```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: checked the change set against its sibling texts and twins.

1. LOW — `docs/overview.md:1474`, the `decision replace` paragraph.
   - It still reads "refuses a file that changes a carry-over block or inserts or rewrites an added entry".
   - The fix added `CheckRulingsKept` to `replaceFileRefusal` (`internal/loomcli/decision.go`), so a file that drops or changes a ruling block is now refused too.
   - The paragraph the fix edited at lines 1458 and 1476 sits beside this stale one.

2. LOW — `internal/discussionparser/doc.go:41`.
   - The package doc lists the replacement checks and names `CheckCarryOversKept` and its siblings.
   - The new exported `CheckRulingsKept` (`internal/discussionparser/replacecheck.go`) is not named there.
   - I read only that one line, from the earlier grep output; I did not read the rest of the list.

Checked and consistent, no finding:
- The remaining "board note for a new task" sites concern scope changes, plan amendments and dropped Create targets, which a ruling never records. They stay correct:
  - `role-run-calls.md:139`
  - `sampler-template-agent.md:40`
  - `role-autonomy.md:125`
  - `loom-rubric-code-review.md:146`
  - `scopeClosedDropNote`
  - `loomRerouteCapWayForward`
  - `planConflictWayForward`
- The closed-scope route reads the same across these edited sites:
  - `decisionWayScopeClosed`
  - the `bouncerdecision.go` brief
  - the `parentreview.go` way forward and help
  - the `role-landing-halts.md` lines
  - the `fixerrun.go` way forward
- `parentreview_test.go`, `bouncer_decision_test.go` and the three `landingshed` tests now assert the new texts.

Tool calls (1 of 6): one `sed` and `grep` read of `role-run-calls.md:134-142`, `sampler-template-agent.md:38-42`, `role-autonomy.md:122-127` and `role-code-review.md`. My context held only grep hits for these, not their surrounding text.

Throwaway repositories created: none.
