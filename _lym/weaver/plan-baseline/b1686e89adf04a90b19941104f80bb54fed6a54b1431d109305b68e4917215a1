# Card 24 — orchcli-beam-flows

**Edit:**
- `internal/orchcli#TestOrchInBeam`
- `internal/orchcli#TestInstallPushNotifier`

**Delete:**
- `internal/orchcli/refusal_integration_test.go`
- `internal/orchcli/reconcilenotifier_integration_test.go`
- `internal/orchcli/notifyhalt_integration_test.go`
- `internal/orchcli#TestCreelNoticeTags`

**Uses:**
- `internal/orchcli#startCreelDaemon`
- `internal/orchcli#startHubOrchDaemon`
- `internal/orchcli#postedMails`
- `internal/orchcli#writeBeamAutonomy`
- `internal/orchcli#refusalCase`
- `internal/orchcli#TestWireCLI_EndDobbyMarksItsEndForTheNextDriver`

**After:**
- `21-orchcli-rigs`
- `22-orchcli-rules`

**Intent:**
Make `internal/orchcli`'s `tier1` flows the three D4 names, over the rig card 21 made.

- Beam up and down in a beam worktree: `TestOrchInBeam` becomes a table that brings the orch up in a beam pair through `BeamUp`, reads it among the hub's orchs, and brings it down through `BeamDown`, asserting the envelope, the hub's orch listing and the saved state.
  It takes `TestOrchIntegration_Refusals`'s cases as rows: `BeamUp` from a task pair and from a worktree that is neither prime nor beam is refused with the geometry's way forward, the only real-hub reach of `readBeamFacts`.
  Its permission-mode step becomes a row too: with `orch.permission_mode` set to `prompt` in the Bolt checkout's config, `status` refuses with the fix its refusal names today.
- The dobby's end: `TestWireCLI_EndDobbyMarksItsEndForTheNextDriver` stays as it is, the flow over its re-executed stand-in.
- The push notifier through a creel daemon: `TestInstallPushNotifier` becomes a table over the rig's creel and hub-orch daemons whose rows post a refused push's notice from the board worktree and from a pair, a reconcile notice through `reconcileNotifierFor`, and a halt notice carrying the run's autonomy (`writeBeamAutonomy`); a notice of another hub is not posted.
  Each row asserts the mail the daemon holds: its strand, signer, tags and stamped line.
  It holds the cases of `TestReconcileNotifierFor`, `TestNotifyHalt_CarriesTheRunsAutonomy` and `TestCreelNoticeTags`, which are deleted; the push notifier and the strand variable are process-global, so the test stays serial.
- Each flow asserts outcomes the package exports or records (D4).
The flows stay `tier1`, the lowest tier a real hub and creel daemon run in.

**ImpactSummary:** Test-only inside `internal/orchcli`'s `tier1` files: two tests become flow tables and four fold into them; no production file or other package changes.
