```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning each finding's search to confirm every member of its set is covered.

Findings left unchecked: none.

no findings

- F1: the beam carve-out sites are all updated. The other `TargetRefused` callers (`dobbypushsummary.go`, `restartHubPushers`, `NewDeps`, `Start`) are meant to get the new beam behaviour, and their comments don't state the carve-out. `parentPushState` is the one caller that needs the full refusal set, and it has it.
- F2: I found no remaining doc, `PATTERN` entry or comment saying a non-pusher check pauses on a rescuable divergence or an ended run.
- F3: both named sites (the doc comment and the design decisions) are covered.

Throwaway repositories created: none.

Tool calls:
1. Read `dobbypushsummary.go`, `SettleRefused` and the `TargetRefused` callers, because my context didn't show how the push summary and settle paths use the refusal.
2. Searched for text about refused beam or parent pushes, because the earlier search didn't cover that wording.
3. Searched for text about pausing on a pre-push or divergence stop, because the earlier search covered only a few exact phrases.
