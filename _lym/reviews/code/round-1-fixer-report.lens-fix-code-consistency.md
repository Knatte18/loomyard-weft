```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers every member of each finding's set.

Sets left unchecked: none.

- **LOW**, `_lym/landing/summary.md`, the first "Design decisions" bullet, second sentence (F3's claim): it still says the ratchet "fails it only on the measures past their allowance in both runs". The fix reworded that claim in `pattern/PATTERN-test-speed.md`, the `checkCosts` doc and `internal/gatecli/budgetdoc.go` but not here. A re-run that is void or unmeasured, or on another host with no CPU baseline, leaves a one-run finding (`confirmed`'s early returns and its other-host branch in `internal/gatecli/ratchet.go`). The same summary says so in its paragraph on `repeated`, so the two disagree.

The other sites I searched agree with the change:
- No tracked code or docs outside `docs/research` and tests still use `cpuMeasure`, `cpuSlackSeconds` or the old "again in its re-run" wording.
- `template.yaml`, `gateslot/doc.go` and `budgetdoc.go` showed no contradicting line in the matches.
- The remaining "both runs" matches are about the time budget, where the claim holds.

Tool calls:
- `git grep` for "both runs" and similar phrasings across code, patterns and docs, because my context held only a narrower grep taken before the edits.
- `git grep` for the old constant names, `CostFindingLine`, its old wording and the CPU factor key across tracked files, because my context lacked the sites in config, template and package docs.
