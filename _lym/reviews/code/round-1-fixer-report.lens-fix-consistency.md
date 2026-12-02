```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- F1: `wantArchiveTag` is a literal helper in package `fabricengine_test`. `WithRemote` already uses it, so the two subtests now agree. The `fabriclayout` import stays in use elsewhere in the file.
- F2: the summary's blast radius now reads `git`, and `lym loom validate-description` returned ok. The `**Door:** two-way` line is unchanged.
- F3: the shortened `lockWaitHook` doc comment now matches the group style of `AwaitLockWaitForTest`. No other comment lists the locks. The only other references to the hook are the install in `export_test.go:1067` and the call at `pushanchored.go:129`.

No throwaway repositories created.

Tool calls:
1. `grep` for `lockWaitHook` and `signalLockWait` under `internal`: my context didn't show the other comments or uses of the hook, which a stale list would sit in.
