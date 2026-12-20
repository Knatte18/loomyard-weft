```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that the F2 header edit agrees with its surroundings and twins.

Sets left unchecked: none. F1 is `decision`-class, so the fixer made no change for it.

no findings

Tool calls:
- One `grep` for the header's claim across `internal/preflight`, `docs` and `_lym/landing/summary.md`, because my context did not show whether another file repeats it. The only hit for the claim is the edited line; the summary matched on its title alone.
