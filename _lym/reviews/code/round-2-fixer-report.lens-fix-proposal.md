```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals for F1 and F4 as the fixer carried them out.

Proposals challenged:
- **F1** (activeLaunch{} for a resume that no record decides): I found no case with a wrong behaviour. The relaunch, usage-limit and crash-resume paths that name a run directory with a registered record never reach the zeroed session. Without a deciding record, both sides now use the same pin, setting and `reserved` 0.
  - The cost is that such a pick is rated by account-level rates, not the launch's kind and model, and its ledger pick record reads "a session of no known kind". The proposal chose that, and a forecast never stops a run.
- **F4** (clear every wait on `startReady`'s early returns, extended to non-scheduling ticks): no findings. A flapping ready read or catch-up will log `hold start …` again after each clear, which counts as a new episode.

Findings:
- **LOW**: `internal/shuttleengine/claudeengine/accountenv.go`, the `launchRequest.session` field comment, is now stale.
  - It still says "session is the kind and model of the launch's session, which an auto pick weighs and records."
  - `resolveLaunchAccount` now overwrites it with `activeLaunch{}` whenever `launch.resume` is set, so a resume's pick neither weighs nor records it, although `Prepare` still fills it in on a resume.

Tool calls:
1. Grep of `docs/reference/claude-accounts.md` and `docs/overview.md` for resume and kind wording, because my context lacked those passages. Nothing there contradicts the change.
2. Read of the `AccountWait` comments in `internal/dobbyengine/state.go` and a grep of the `ResumeSessionID` writers, because my context held neither. The comments still hold.

I created no throwaway repositories.
