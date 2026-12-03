```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope

**Decisions (goal points of the decision record's `## Goal`; no `Added after Discussion` entries)**
- G1 — drop-session-color: lym stops typing the session colour; `typeStartupColor`, `typeColor`, the engines' `ColorSequence`, and the orch watcher's colour step and reload colour step go, with their tests and any config key that only feeds them; Reed's segment colours stay.
- G2 — issue #381: the computed-rm guard judges only rm's own arguments (or names the trigger in its refusal).

**Per change**
- C1 shuttleengine start-path colour removal (`typeStartupColor`, `typeColor`, `Runner.TypeColor`, `Engine.ColorSequence`, `Spec.ColorByCaller`; run.go, session.go, engine.go, spec.go, accountrelaunch.go; run_test, session_test, enginedispatch_test, fakes_test, remotecontrol_test) → G1.
- C2 claudeengine `color.go` + `color_test.go` deleted, doc.go and start_test.go hunks → G1.
- C3 codexengine `ColorSequence` stub + test row, shuttlefake `ColorSequenceFn` + tests → forced by C1 (interface method removed).
- C4 orchengine watcher start colour and reload colour step, `State` fields, `Session.StrandColor` seam, doc.go, tests, `removedColorReloadStep` → G1.
- C5 orchcli `StrandColor` + `ColorByCaller` on the orch spec, start_test → forced by C1/C4.
- C6 creelengine/creelcli `color` command out of the closed set and delivery, doc, verbs/journal/delivery tests, smoke test → G1 (the command only fed the watcher's colour steps; "any [path] that only feeds them").
- C7 `cmd/lym/filelength_test.go` ratchet entries for watcher.go and run.go lowered → forced by C1/C4 (PATTERN-file-length).
- C8 shellguard `computedRmPattern` row, comment, new `rows_integration_test` rows → G2.
- C9 commit 06183a011 regenerated `settings-golden.json` (the 65 testdata pieces) → forced by C8.
- C10 commit 2f06c2878 comment wrapping in watcher_test.go/rows.go → forced by C4/C8 (lint follow-up on their own lines).
- C11 commit b10969489 `creelengine/peer_linux.go` EINVAL/ESRCH from SO_PEERPIDFD read as a reaped peer → **none**.

**Per decision**
- G1 → C1, C2, C4, C6 (with C3, C5, C7 forced).
- G2 → C8 (with C9, C10 forced).

**Findings**

1. **MEDIUM | scope | `internal/creelengine/peer_linux.go:52` (new EINVAL/ESRCH case) and `:65` (`return p.reaped`)** — Commit b10969489 changes how the creel daemon classifies a reaped peer's pidfd refusal; neither goal point asks for it. Evidence: decision record `## Goal` holds only the session-colour removal and issue #381, with no added entries; commit body (git log over the range) frames it as fixing `TestDaemon_PeerGone` on newer kernels, and `_lym/landing/summary.md` section "Creel: a reaped peer" describes it as its own change. It is not forced by any traced change (no colour or rm-guard change touches peer reading). Fix: leave the code in place and defer the scope ruling to the run's parent, since the record takes no new entry once review has begun; the parent either rules it in or files it as a board note for a new task — do not revert.

2. **MEDIUM | scope | `internal/loomcli/integration_driverbootstrap_test.go:47-51`, `internal/loomcli/smoke_driverstrand_test.go:82-84`** — G1 asks for the colour's "tests" to go with it; the diff leaves two loomcli test stubs built around the typed `/color` line. Evidence: their doc comments say "The one typed line is the `/color` command shuttle types for the driver's colored segment", and both stub scripts block on `IFS= read -r line` for it. After C1 nothing is typed, so the integration stub never reaches its report write (handler's tier-2 run of `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver` failed: "no single drive-report-*.md file appeared … within 10s"). Fix: drop the `read` and second `box` from both stubs and update their comments. (Correctness side belongs to other lenses; this records the goal point's "with their tests" left unfinished.)

Tool calls:
1. `git show --stat` of 2f06c2878, 06183a011, b10969489 — to see which files each fix commit touched; context held only the combined diff.

No throwaway repositories created.
