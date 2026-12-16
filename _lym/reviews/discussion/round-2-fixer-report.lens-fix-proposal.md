```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer applied as written (fix-proposal lens).

Applied as proposed: F1, F2, F3, F4, F5, F7, F8, F9, F10, F11, F12. F6 went slightly further than proposed: a named waiting issue is kept out only while the listing still shows it untrusted.

**MEDIUM — F4, D10 drift bullet ("each worktree's tracked drift.yaml, by a carry with a marker of its own per worktree")**
A worktree created after the change has no marker until its first walk.
- Concrete case: after the upgrade the operator makes a new worktree and sets `drift.judge_ask_parent: false` in its tracked drift.yaml before the hub walk reaches it.
- That walk finds no marker in the worktree's records, so it drops the `false` and commits the drop.
- This breaks the bullet's own rule that "a `false` set later is a choice to keep".
- The bullet covers only worktrees forked as a pair ("a pair forked later inherits the marker"). Nothing gives the marker to a worktree that starts fresh from the base.
- What would close it: a new worktree is created with the marker already in place, or the carry applies only to worktrees whose records predate the change.

**MEDIUM — F10, D5 ("A taken-over held halt that rests on an escalated round and still owes its hold or line is dropped")**
Dropping the item loses a live halt.
- Concrete case: the old module held a halt on an escalated round and had not yet posted its line. After the takeover the run relay drops it.
- The run stays halted. The halt is not stamped `settle: operator`, so no knock-off covers it.
- D3 makes it a stop the orch settles, but no line ever reaches the orch. Silence is exactly what D8's text elsewhere guards against ("so triage never stalls unseen").
- What would close it: send the owed line to the orch unrelayed instead of dropping it, as D5's bound does for a stale run relay ("sends every item to the orch unrelayed").

**LOW — F7, D5 ("at the takeover each slug of `Offered` is recorded as offered at the `revised` values the first `release-offers` read gives it")**
The bound has no time limit on a hub that is at `halts` at the upgrade.
- The run relay moves the maps at its first tick at every level. The module's first `release-offers` read happens only once the module runs (D7: "only while the module runs").
- Concrete case: a hub ran at `full`, sits at `halts` at the upgrade, and goes back to `full` months later. Every draft in the old `Offered` map is stamped with its current `revised` and is not offered again, even if it changed during those months.
- Today the digest comparison would offer each changed draft again.
- So "a draft changed between the old module's last tick and that first read" can cover an unbounded stretch. The bound should say so, or convert only when the old module's last tick is recent.

**LOW — F3, D8 ("A module line with no note left is dropped and not mailed to the orch, since the next board read no longer covers those notes")**
The stated reason holds only if the dobby's filter and the verb's filter match exactly.
- D7 says a dropped line's notes "stay fresh and the dobby lines them again on a later tick".
- If any note passes the dobby's filters (`covered`, the decision-title check, the cell split) but fails one of the verb's, it is lined, dropped and lined again on every tick. Nobody is mailed and nothing is logged.
- Example: the verb's "no open note under the worktree's beam" has no named counterpart in the dobby's line.
- Logging the drop once per episode, or mailing a line that is dropped twice in a row, would keep it from stalling unseen.

Tool calls: none. I created no throwaway repository.
