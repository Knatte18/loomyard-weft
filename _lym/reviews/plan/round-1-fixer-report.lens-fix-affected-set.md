```yaml
lens: fix-affected-set
outcome: reported
```

Task: I checked whether the fix covers every member of each set-shaped finding.

Unchecked, meaning no search was rerun:
- F8 and F10: each only removes a wrong example and leaves the general rule.
- F2, F5, F9 and F12: checked from context only.

F3, F6 and F13 have no set premise.

Findings:

1. **LOW**: `_lym/plan/18-cli-reset-flow.md`, host-run setup list (F4).
   - The list leaves out two members of the setup that `newHostResetFixture` does: the batch's report written with `runplan.WriteReport`, naming the report head, and the pushed batch commits with the batch's `StartSHA`. `internal/webstercli/hostreset_test.go:64-92` has both.
   - The step "does its own setup", and `ResetForTent` reads that report. `RefusesALinkedReport` also plants on it.
   - Step 2 says to `t.Setenv` `CLAUDE_CONFIG_DIR` but gives no value. The fixture sets it to `""` (line 97), and any other value misses the transcript that `WriteMasterTranscript` writes under `HOME/.claude`.

For the other sets I found nothing missing:
- **F7:** the only other caller of `newVerifyFixture` is the parity test (`verify_parity_integration_test.go:76`), and card 20 moves it.
- **F1:** `sync_integration_test.go`'s two folded tests set no environment variable or log sink.

Tool calls:
- grep for `newVerifyFixture`, `verifyGateConfig` and `verifyFixture`: my context did not show the parity test's callers.
- grep of `sync_integration_test.go` for `Setenv` and test names: the file was not in my context.
- grep of the plan cards for stale `Execute`, batcher and `verbs_test` mentions: it covers the cards my context did not show.
