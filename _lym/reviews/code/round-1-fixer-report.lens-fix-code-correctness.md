```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix's change set.

**Findings:**

1. **MEDIUM.** Changed text: the rename of `internal/reedengine/clientflow_integration_test.go` to `clientflow_integration_linux_test.go` (commit `d069996ab`).
   - **Summary:** two scenarios that ran on every platform are now compiled on Linux only.
   - **Evidence:** in `d069996ab^`, `upPinsTheMouseOptionAtBoot` (`MouseAtBoot`) and `upDoesNotToggleMouseOnALiveSession` (`MouseNoLiveToggle`) call neither `skipClientScenarioOffLinux` nor `t.Skip`. Only the other ten scenarios did.
   - **Effect:** on Windows, those two no longer exist. The F1 finding asked to drop only GOOS skips, and the premise "`TestAttachedClient_RealTmux` is all Linux-only" is false for these two. The Windows vet passes either way, so nothing catches the loss.
   - **Possible fix:** move those two scenarios, with `readMouseOption` and their registrations, to a place every platform compiles.

I found nothing else. I checked `boundTo`, `runBound`, `runFamilySubtests`, `runOnPOSIX`, the appended CLI subtest, the pty stubs and the folded F2 subtests.

Tool calls:
- One `git show` of the old clientflow file piped to `awk`, to see which scenarios had no skip. My context held only that file's head and the call line numbers.
