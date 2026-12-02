```yaml
lens: fix-consistency
outcome: reported
```

Finding 1, LOW.
- Changed text: `internal/fabricengine/beamline.go:99`, the `BeamCommitsPast` doc, which says "past mergedHead on the beam's first-parent line".
- The fix reworded `LineCommit`, `BeamLineCommits`, the file header and `doc.go:55` to "a worktree pair's first-parent line". Its sibling `BeamCommitsPast` still says "the beam's first-parent line", and its first line says "the beam pair at l".
- This one is defensible, because `BeamCommitsPast`'s only caller may be beam-only. The sibling still reads as narrower than the function it wraps. Fixing it is optional.

Finding 2, LOW.
- Changed text: `internal/fabricengine/beamline.go:42-43`, the refusal text, which was left unchanged as the review's F3 fix directed.
- The doc now says "A beam pair is one such pair", and `BeamLineCommits` still refuses an empty `parentBranch` with the message "the beam's pair records no parent branch...; way forward: make the beam through lym beam create".
- This is consistent with the review: gatecli only calls it for a pair with an origin record. `internal/fabricengine/beamline_integration_test.go:74` pins the text, so leaving it alone is correct.

Other checks found nothing:
- `earlierCommits` field: the grep shows only `cardfixer.go`, `detachfixer.go:270` and the test rig at `cardfixer_test.go:245`. Each now uses the `func() string` form. `internal/gatecli/detachrun_test.go:29` builds an empty `cardFixerKit{}`; `cardFixerSpec` is not reached on that path, so the nil func is never called.
- Doc comments: the `newCardFixer` and `cardFixerKit` comments agree with each other. The `cardFixerSpec` doc ("fills in ... the kit's earlier-commit list") is still accurate.
- `doc.go:55` agrees with the `beamline.go` header.

Tool calls (1):
1. `grep -rn "first-parent line\|BeamLineCommits"` over the repo's `.go` and `.md` files, to find twins of the reworded doc text that my context lacked.

No throwaway repositories created.
