```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the plan fix (agreement of the changed text with its surroundings).

1. **LOW**: card 11, `Jobs` paragraph. The inserted sentence cuts "It names the stand-in and the way forward" off from the `Refusal` it describes.
   - The paragraph now reads "…gets a `Refusal`, since the stand-in models no guard and no prebuild. Of the other `Guards` fields it applies `PipeWaitDelay`… and ignores `SamplePeriod`, `BusyQuit` and `MemoryQuit`. It names the stand-in and the way forward: …".
   - "It" now reads as the stand-in, the subject of the sentence before it. The `Guards` sentence belongs after the way-forward sentence, or "It" should become "The refusal".

2. **LOW**: card 8, the test-files paragraph. "no target names them" now sits beside a target that names one of those files' members.
   - The fix added `internal/farmserve#tarballFiles` to **Edit** and wrote "…alone change, save in `tarballFiles`; no target names them, since `edit-test-file` admits no test file and no other test member changes."
   - A reader takes "them" to cover `npmlock_integration_test.go` too. It should say that `tarballFiles` is the one test member a target names.

I found no other disagreement between the changed text and its sibling cards, overview decisions or cross-references.

Tool calls: none. No throwaway repository created.
