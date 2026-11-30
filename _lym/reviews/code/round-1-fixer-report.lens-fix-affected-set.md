```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covered every member of each set-premised finding (fix-affected-set).

Findings left unchecked: F4 and F5, since each concerns a single site rather than a set.

- **F1:** complete. A repo-wide search for "fork point", "since the fork" and `forkPoint` finds no remaining site that calls the `--tier0-base` revision the fork point. The remaining hits are the correct "or the fork point when no merge came before" or unrelated merge bases.
- **F2:** complete. The new rows cover no kept tier0, another scoper, the inert-only share, the `targets.Whole` fallback and `allScope`'s precedence. The derive and guard-scan errors were excluded by the review.
- **F6:** complete. The new sentence is the only package-doc statement about the form a `--tier0-base` call records.
- **F3:** one finding.

1. **LOW**: the F3 sentence added to `pattern/PATTERN-gate-slot.md` ("A darn Finalize's tree-scoped call keeps its targets, which the flag does not narrow.") has no twin at the other sites that claim the narrowing.
   - `internal/landingshed/doc.go` (about lines 87–92) still says that when the merge brought parent commits and the key has scope `all`, tier0 runs over the diff's packages, with no darn exception.
   - The `gateAndFix` doc comment in `internal/landingshed/finalize.go` says "The gate narrows tier0 alone when …", also with no exception.
   - The Info log there still says "the gate runs tier0 over the diff from …" for a darn tree-scoped call, where `computeScope` now prints "narrows nothing". F3's summary named this log as part of the defect. The review's fix text did not ask to change it.

Tool calls (5 of 6):
- `git grep` for tier0-base, `--diff` and fork-point wording: the pathspec was rejected, so it returned nothing, and my context lacked a repo-wide result.
- `git grep` for "scope form" in `gatecli`, `gateslot` and `pattern`: needed for F6's set of doc sites.
- Second call of that first batch, a `git grep` for fork wording: it failed on the same pathspec.
- Repeat of the fork-point, tier0-base and `--diff` greps with a valid pathspec: needed for the F1 and F3 sets.
- `sed -n` on `internal/gatecli/doc.go` lines 183–199: the context of the "`--diff` call narrows" sentence was outside what I had read. It is correct as it stands, because `--tier0-base` narrows nothing under dotnet.
