```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F1:** a search for the old wording found no other site that describes a pawl run's Finalize as narrowing. The matches are in `gatecli` (the gate's own flag docs) and `gatecli/doc.go:196`, which says a landing gate can be narrowed by `--diff` or `--tier0-base`. `gatecli/doc.go:196` is about landing gates in general, not a pawl run, so it needs no change.
- **F2:** the set is the test's rows alone. The fixer deleted the two rows the review named, kept `GoFilesAndDocs`, `BeamLanding` and `UnreadableChange`, and updated the test's doc comment to match.

Throwaway repositories created: none.

Tool calls:
1. `grep` over `internal` and `docs` for "unless Finalize narrows", "whole unless" and "tier0-base" in non-test Go and markdown files. My context did not hold the F1 sibling-site set.
