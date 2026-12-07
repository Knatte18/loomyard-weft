```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1–F3 change set.

No findings.

What I traced:
- **`TargetRefused` for a beam pair:** `Start`, the pusher's `Conditions`, `restartHubPushers` and the push summary now read a `not_fast_forward`, `rewound` or `gone` refusal as not standing. The pusher then starts, and its guard rescues the tips before the parent step and the push. Held-back and auth refusals still hold it.
- **`parentPushState`:** a pair parent reads every refusal class through `RefusedPushStands`, and the prime parent keeps the `TargetRefused` path. A read error is returned as before.
- **`guard`'s new branch:** a non-pusher verdict with `rescue` set posts one notice and returns `pushStop` without calling `pause`. The record committer turns that into nil, and `PushTask` returns it as the push's error. Parent-only and shared-branch stops still pause.
- **Tests:** the changed rows in `TestPrePushCheckGuard` and the beam row in the conditions test failed against the old code in the gate run.

The new `parent.Pair` branch in `parentPushState` has no test. The rubric does not count that as a finding here, since breaking it loses no data or run state.

Tool calls:
1. Read `pusherDeps`, `Run`, `attemptPush` and `SettleRefused`, to see what a beam pusher does once it starts; my context held only parts of them.
2. Grepped the `CommitRecord()` callers and read `landingParentTarget`, to check the callers of the changed stop and parent read; neither was in my context.
