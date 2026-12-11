```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which maps each change in the diff to the decision that builds it and each decision to the changes that build it. I made no tool calls, so the plan cards 1–10 are not read beyond `00-overview.md`.

**Per change (diff → decision)**
- `internal/strandbroker/*`: D2 placement (`Place`), D3 request set, switch-off and no-tenter refusals, D4 scope (`Decide`), D5 typed spec and gated kinds, run directory, `spawnRunner`. It also builds the loom-resume amendment and the no-tenter-names-the-binary amendment.
- `internal/creelengine` (`broker.go`, protocol, `server.go`, `doc.go`, test): D1 broker verbs behind a seam, with the peer handed across it.
- `internal/creelcli` (`daemon.go`, `doc.go`, `spawn.go`): D1 seam filled in `daemonOptions`. `ErrDaemonNotSpawnedUnderTest` is forced by the dobby test.
- `internal/beamcli` (`dobbyprime.go`, `doc.go`, test): D1 dobby restart while tenting is on.
- `internal/reedengine`:
  - `identity.go`, `reconcile.go`, `lifecycle.go` and `resumelaunch.go` build D3's reap sparing and resume restore. The `resumelaunch.go` extraction is forced by the file-length ratchet.
  - `TakePanesFromRecords`, `hold.go`, `spawn.go`, `replace.go` and the `strand.go` kill sites build D3's end and relaunch from the record's pane.
  - `ReplayStrand` builds D3 `replay`.
  - `Bindings()` builds D2 placement.
- `internal/loomcli/brokerrun.go` plus the `cli.go` pre-run skip: D5 host runner and kinds, and the loom-resume amendment. The pre-run skip is forced.
- `internal/webstercli/run.go` (`RunAndSync`): D5 webster kind.
- `internal/runproc`: D5 `RoleBrokerRunner`.
- `internal/shuttleengine`: D3 required-tenter mode and D5 `RelaunchUnderAccount`. The guard-exemption edit builds the fourth amendment, and the completion-signal audit entry is forced by `RelaunchUnderAccount`.
- `internal/shuttleparity` (`skippedPlaces`) and the `promptengine_enforcement_test.go` edit: fourth amendment, the exemption by file name.
- `cmd/lym` (the `removestrand` allowlist, the `filelength` ratchet), `pattern/PATTERN-shuttle-provider-seam.md` and the `Loosened-Check:` trailer: forced by the broker's `end` calling `RemoveStrand` and by the `lifecycle.go` extraction.
- `docs/overview.md`: forced documentation.

**Per decision (built by)**
- D1: creelengine, creelcli, beamcli, strandbroker. The tented verb's retry is out of scope by the record's own text.
- D2: strandbroker `Place` and `recordsOf`, `ScanStrandIdentities`, `ServerPanes.Bindings`. Reed's binding set and clear points (add, resume, replay, relaunch, reconcile, hold, rebirth) are not in this diff. I assume the earlier identity-record task landed them, and I did not verify that.
- D3: strandbroker `Decide`, the reedengine record-pane mode, `ReplayStrand`, shuttle `RequireTenter`.
- D4: `decide.go` and `decidestart.go`.
- D5: `decidestart.go`, `handlereffects.go`, `rundir.go`, `brokerrun.go`, `RunAndSync`, `RoleBrokerRunner`.
- D8: the `Decide` refusals, `requireTenting` and `tenterRequiredError`.
- D9: no diff change, as the record says. The board holds the note `creel-mail-sender-identity` in `closed-area`, so it is built.
- Amendment loom-resume: `decide.go:276-281` and `runBrokeredLoomResume`.
- Amendment per-anchor records: `ScanStrandIdentities`, which filters by `Socket`.
- Amendment no-tenter message: `requireTenting` and `runBrokered`.
- Amendment guard exemptions: `shuttleengine` and `shuttleparity`, by file name.

**Findings**
1. MEDIUM, class `scope`. D5 limits `Display` "to the target worktree's session". The broker never checks it, so `Spec.DisplayAnchor` goes unchecked through `decideStart` and `checkSpecRequest` (`internal/strandbroker/decidestart.go:752-779`) into `render.Display{Anchor: ...}` (`internal/loomcli/brokerrun.go:413`). No change builds this bound.
2. LOW, class `scope`. `checkSpecRequest` also refuses the `driver` role (`decidestart.go:764`). D4 and D5 name only the orch role. This is stricter than asked, but plausibly forced by "only a gated loom-driver start mints the driver".
3. LOW, class `scope`. `restoreRecordBindingsLocked` is also called from `AddStrandUnless` and `reclaimDeadNameLocked` (`internal/reedengine/strand.go:294,632`). D3 names only resume. `planReconcile` also keeps an own window holding a record-bound pane (`reconcile.go:131-153`), beyond "counts a pane as tracked". Both are probably forced by "every reed op loads `reed.json`", but no decision text licenses them.
4. LOW, class `scope`. D5 says webstercli exports its run deps. The diff exports `RunAndSync` (`internal/webstercli/run.go:43`) instead, which also does the fabric sync, as `lym webster run` does. The behaviour matches the verb, but the shape differs from what the record and plan card 5 name.

No tool calls made. No throwaway repositories created.
