```yaml
lens: fix-proposal
outcome: reported
```

Checked the reviewer's proposals that the fix carried out as proposed (F1–F7).

1. **LOW: the F6 comments, and the `Threshold` comment from F1, leave out limits that F1 and F2 added.**
   - **Changed text:** `internal/fabricengine/config.go`, the comments on `PushNoticeAfterKey` and `PushTiming.NoticeAfter`: "A wake of the machine starts the time again, and a notice of a landing gate that judged no code waits as long after a wake."
   - **Case:** a push is refused and the machine wakes 5 minutes before the threshold check. These comments say the time starts again, but `summarisePushes` posts at once because `refusedStands` is true. After repeated sleeps with two thresholds of awake time spent, the time does not start again either.
   - **Evidence:** F6's proposed sentence was written for the pre-F1 behaviour. The same change set gave `template.yaml` the qualifier "but not while a refused push stands nor past twice the value of awake time", so the two now disagree.
   - **Smaller instance:** `PushSummaryDeps.Threshold` names the refused-push exception but not the two-threshold bound.

I found no concrete breakage in the F1–F5 or F7 code changes. For F3, the answerer entry is removed only after the question was asked of the orch (`relayer.go`, `send` then `addForward`), so a failed hand-on keeps batching as intended.

No throwaway repositories were created.

Tool calls:
- One `sed`/`grep` read of `internal/relayengine/relay.go` and `relayer.go` (`addForward`, `dispatch`, `send`), because my context did not show when an answerer entry is removed on forward.
