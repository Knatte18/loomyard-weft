```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F7 fix change set.

**Sets left unchecked:** none. I did not re-search the sets behind F1 and F6 (merged jobs and spec sections), which the transcript already covers.

**Findings:**

- **LOW**, `contracts/specs/loom-run-calls-spec.md`, the new sentence in `## The arbiter at a review escalation` (F4): "where a rule there names a step only the run's parent takes, such as asking the operator, … the arbiter hands on instead" can be read as making the arbiter hand on whenever the tmux-tier rule comes up.
  - That rule (spec lines 41–43) gives the parent two options: ask the operator, or name the package's or one test's run.
  - `loom-template-arbiter.md:73-74` tells the arbiter to hand on only when the board entry or decision record itself asks for the whole run, and "otherwise name the package's or the one test's run that counts as the proof."
  - The arbiter's prompt is the more specific text, so the risk is small. Swapping the example for one with no alternative, or dropping "such as asking the operator", removes it.

No other disagreement found:

- **F2:** the run post holds the only never-ask sentence among the autonomy texts.
- **F3:** the new wording agrees with spec line 101.
- **F5:** the new wording agrees with the discussion and code seat subjects.
- **F7:** no "cause list" reference remains in `contracts` or `internal`.
- **F1, F6:** the `_lym/landing/summary.md` bullet matches the new rows.

Tool calls:

1. Grep for "cause list", "decide step" and "What to do" across `contracts`, `internal`, `docs` and `pattern`: my context did not show the siblings of the F3 and F7 wording.
2. Grep for "tmux tier" across `contracts`, plus the seat constructors in `internal/loomcli/parentseatwiring.go`: my context lacked the other tmux-rule copies and what each request line's subject names.
