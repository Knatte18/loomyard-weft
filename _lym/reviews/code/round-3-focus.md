---
round: 3
focus:
  - "cmd/lym/main.go `installHostWaitLimit`: does every process that has a strand, bar an internal command and a detached child, get a bounded host-wait limit from `shuttleengines.KeepWarm`, including when `lymcwd.CwdFrom` or `lymcwd.Resolve` fails? Settle whether any agent-facing git network call can still sleep with no cap."
  - "internal/gitexec/gitexec.go `runCoreWithin` and internal/gitexec/hostgate.go `awaitHost`: after `pauserecord.Network` holds a call (`held > 0`), does any host wait still run while the call's in-flight marker is written, and can one call's host waiting in total exceed the installed limit? Check gitexec/doc.go's Host wait section and the `runCoreWithin` doc comment against the code."
  - "internal/fabricengine/template.yaml `push_ceiling_s` comment and the doc comments of `PushCeilingKey` and `PushTiming.Ceiling` in internal/fabricengine/config.go: do they name every use of the key, including `NetworkWaitCeiling` fed from `timing.Ceiling` in internal/loomcli/drivewiring.go and internal/battencli/drive.go?"
---

Round 3 re-checks the three keys still open after round 2; the other round-1 keys are resolved.
