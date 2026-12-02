```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Lens: fix-affected-set. I checked F1 and F3, the two findings whose premise is a set. F2 removes one assertion, so it has no set to check.

- **F1:** `earlierCommits` has exactly three sites: the field's assignment in `newCardFixer`, the call in `cardFixerSpec`, and the test rig. All three use the `func() string` form.
- **F3:** `LineCommit` and `BeamLineCommits` are described correctly in the `beamline.go` header, the `LineCommit` comment, the `BeamLineCommits` comment and `doc.go:55`. The `BeamCommitsPast` comment at `beamline.go:99` ("the beam's first-parent line") is untouched. The review did not name it, and `BeamCommitsPast` still has only beam callers (`beamcli/deps.go:552` calls `BeamLineCommits`, not it), so it stays accurate.

Tool calls:
1. grep of `.go` files for `earlierCommits` uses: the field's full set of sites, not in my context.
2. grep of `.go` and `.md` files for `LineCommit`, `BeamLineCommits` and "beam pair … line" wording: the full set of doc and caller sites, not in my context.

I created no throwaway repositories.
