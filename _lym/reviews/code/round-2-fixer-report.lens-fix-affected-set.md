```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: rerun the set searches behind F1 and F3 and check the fix covers every member. F2's premise is a single call site, so I left it unchecked.

- **F1 (installers of the cap):** `cmd/lym/main.go:157` is the only production call to `gitexec.SetHostWaitLimit`. It has no early return left except the three the review said to keep (empty strand, internal command, detached child). The only other caller is a test, `hostgate_integration_test.go:74`.
- **F2 (callers of `awaitHost`):** the only caller is `gitexec.go:290`, and it uses the new signature. Nothing else needed updating.
- **F3 (users of the ceiling):** the sites that read `timing.Ceiling` are `NetworkWaitCeiling` in `loomcli/drivewiring.go:322` and `battencli/drive.go:297`, plus `runpusher/run.go:659`, which is the push-interval use the comment already named. The fix covers the driver's wait through the `PushCeilingKey` doc comment, the `PushTiming.Ceiling` field comment and `template.yaml`.
- **Not rewritten (scope, not a defect):** `sheddriver/drive.go:145` and `sheddriver/doc.go:70` already describe the driver use, and the PATTERN files already name `push_ceiling_s` for those waits.

Calls made, 1 of 6 allowed:
1. One combined grep for `SetHostWaitLimit`/`awaitHost(` callers, `Ceiling` users and files naming `push_ceiling_s`. The context lacked a repo-wide caller and consumer search for these sets.

No throwaway repositories created.
