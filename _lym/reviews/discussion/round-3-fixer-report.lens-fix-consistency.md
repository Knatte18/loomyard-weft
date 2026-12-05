```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F20 change set agrees with the sibling text it touches, as the fix-consistency lens.

Two findings, both LOW.

1. **LOW: Auto-mode assumptions misses the new auto-pick.**
   - Changed text: the new ledger line in `support-log.md` that opens "Auto-pick: accept the risk that a uv-managed CPython does not run from the farm's toolchain directory…".
   - Summary: the support log now records accepting this risk as an auto-pick. The record's `## Auto-mode assumptions` section was left as it was, so the record does not list the pick.
   - Evidence: the record's Auto-mode assumptions list ends with "A uv-managed CPython or no farm (D6)." and "Card scope as diff until D9 (D1)." Neither covers accepting the risk that a managed CPython does not run from the farm's toolchain directory. Every other ledger auto-pick that shapes the record has a twin in that list. Examples are "pytest only (D5)" and "Imports resolved by path suffix (D2)".

2. **LOW: D8 does not list D6's new farm-failure bound.**
   - Changed text: D6's new Bound sentences, ending "So every python tier the farm runs fails until the tiers run on this machine, with `--host local` on the call."
   - Summary: D8's farm bullet lists the farm bounds `docs/python-hub.md` must state. It does not include this new bound or its `--host local` way out, so the hub doc would leave out the one recovery step.
   - Evidence: D8's farm bullet reads "…the glibc bound, the JUnit file's 32 MiB bound, and what keeps a run local (D3, D6, D7)." That bullet names D7's and D3's bounds but not this one. The `Review:` acceptance row then checks only "each point D8 lists".

I created no throwaway repository.

Tool calls:
- grep for "operator", "relocat", "toolchain directory" and "open risk" across `support-log.md` and `decision-record.md`. I made it to find stale twins of the deferred-risk wording that my context had not searched.
