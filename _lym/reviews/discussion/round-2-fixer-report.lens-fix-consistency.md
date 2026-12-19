```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: does the change set agree with the sibling decisions, criteria and cross-references it touches?

Checked, and they agree with the change:
- D4's new hider types against the Review: D4 criterion. The criterion only bars fake engine types outside the rig files, so a hider in the rig is allowed.
- D7's `--host local`, passed-call and `tier_runs` wording against its twins. The Review: D7 criterion and the plan-writer note were both changed to match.
- The D5 criterion's "D7's after figure" still points at a defined figure.

Findings:

- LOW — `_lym/discussion/support-log.md` has no record of this round's changes to D4 and D7. Round 1's entries (lines 75-83) recorded that round's changes. Line 83 still reads "D4 names `ForkAuditor` as the plain fake's one capability", and the D4 fix now contradicts that. Line 75 describes D7 without `--host local` or the `tier_runs` evidence. A reader of the log sees the superseded state as the latest. Evidence: support-log.md:75, :76, :83.

Tool calls:
- grep of `_lym/discussion/support-log.md` for D4 and D7 terms: that file is in the write surface and was not in my context.

No throwaway repositories created.
