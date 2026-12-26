```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the consistency of the fix's change set against its siblings and against each finding's set.

Sets left unchecked: none. F5, F7 and F8 needed no search beyond the inherited context.

no findings

Noted but not counted, since the fix made none of these wrong:
- `loom-rubric-code-review.md:65` and its brief name only the tmux-tier run. The shared "What a run is refused" fragment they point to already covers an unbilled `tier3`.
- `PATTERN-test-stand-ins.md:98` ("no gate runs `tier3`") reads as a statement about this repository's own `tier3`.

Tool calls made:
1. Grepped the fixer and loom stencils for other test re-run instructions (F3); only the card body had been shown.
2. Grepped contracts, `pattern`, `internal` and docs for twin statements (F4, F9, F10, F11).
3. Grepped for other one-test call forms (F1); the sites outside the edited files were not in context.
4. Grepped `gatecli`, `gateslot` and `gatecore` for other printed tier calls (F6), including `printNotRunTiers`.
5. Grepped the rubrics, arbiter, autonomy post and run-limits fragment for other statements of the run-call rule (F10); their text was not in context.
6. Read `filteredNoTestNotice` in `tierrun.go` and the callers of `filterInPlaceOfTargets` (F6); neither was in context. Both lead to calls the gate accepts when the call already names one test.
