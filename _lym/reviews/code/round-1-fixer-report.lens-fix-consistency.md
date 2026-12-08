```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix set agrees with its siblings and that no change was left without its twin.

1. LOW — `internal/loomcli/gotoresume.go#reopenJudgeWindowAfterGoto` (wrapper reached by F5's new error). The goto now reports two ways forward that disagree. F5's inner error says "lym drift amend <slug> --restore, then run lym loom goto --to <row> again". The wrapper adds `way forward: run "lym loom goto --to %s" again, which sets it aside`, and that goto keeps failing until the restore has run. Evidence: verifywindow.go returns the new `case rec.Mismatch:` error, and gotoresume.go:52-53 wraps every error with that fixed way forward.
2. LOW — `internal/driftengine/doc.go:286-287`, the twin of F5's doc change. The package doc still says "A goto onto Drift-Verify or Drift-Recheck sets the snapshot aside through ReopenJudgeWindow instead". It doesn't say the goto now refuses over records that differ from their commit. verifywindow.go's doc changed to "Over records that differ from their commit it sets nothing aside and returns an error naming the restore"; the package doc was left as it was.

Checked and in agreement:
- The amend help text in driftcli/amend.go ("a path the judge guard named, written as its halt names it") and doc.go:175 match F1's new rule.
- driftcli/doc.go:52-53 still matches.
- The shedrecipe seam list, verify.go's requireSeams, envkit and batten's intentionallyNil were all extended together.
- The halt texts that `pathChangeText` builds match what `haltedPaths` parses.

Tool calls: one grep of driftcli/doc.go and driftengine/doc.go, for the accept, restored and left-out phrases and for ReopenJudgeWindow/Mismatch, to check doc twins my context did not hold.

No throwaway repositories created.
