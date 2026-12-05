```yaml
lens: code-scope
outcome: reported
```

**Decisions**
- G1 — board Goal "Idea": build the shared build store on the farm so farm tier runs of different tasks reuse one another's build output. (Narrowed by A1, which wins.) → built by C1–C3 (C4 forced).
- G2 — board Goal "Idea": record the before and after time of one farm tier run. (Amended by A2.) → built by C6.
- A1 — Added after Discussion "Shared caches for test farms only": a `-test-caches <dir>` test flag beside `-test-toolchains`; non-root test servers of one gatecli binary share one per-language cache dir, made once per binary; production code unchanged. → built by C1, C2, C3; C5 contradicts its "Production code is unchanged".
- A2 — Added after Discussion "Two farm measurement calls" → built by C6 (summary's `## Timing` table).

**Changes**
- C1: `farmwire.TestCachesFlag` + `serveOptions` parse of `-test-caches` behind `-test-root` + lymfarm doc line → A1.
- C2: `farmserve.Options.SharedCaches`, `ramRoot.linkSharedCaches`, `prepareRAMRoot` non-root branch, farmserve `doc.go` lines → A1.
- C3: gatecli `farmSharedDir`/`farmToolchains`/`farmCaches`/`sharedFarmFlags`, `farmRig.ownCaches`, `startServer` and the auth test's argv in `farm_integration_linux_test.go` → A1 (replaces `sharedFarmToolchains` with the "made once per binary" type A1 names).
- C4: `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` sets `rig.ownCaches = true` → forced by C3 (the test reads what an empty-cache farm lacks).
- C5: `lymtemp` `run.remove` now calls `removeTreeMakingWritable`, plus the `lymtemp/doc.go` line → **none**; it is a production behaviour change; no `Pattern-Departure:` trailer.
- C6: `_lym/landing/summary.md` Timing figures (not code) → A2.

**Findings**

1. MEDIUM · scope · `internal/lymtemp/run.go:80-84` (and `internal/lymtemp/doc.go:23`)
   - Summary: the diff changes production `lymtemp.Remove` — every lym process's exit now walks and chmods its whole run directory before removal — though A1 says "Production code is unchanged", and no `Pattern-Departure:` trailer explains it.
   - Evidence: `_lym/discussion/decision-record.md:23` ("Production code is unchanged."); `run.go:84` calls `removeTreeMakingWritable(u.dir)` in place of `os.RemoveAll`; `lymtemp.go:59` `Remove` is called from `cmd/lym/main.go`.
   - Not forced by C3: the read-only module dirs needing opening arise only from the test binary's shared cache, which test-only code can open before removal (the test binary's exit path is `tmuxkit.Main`'s `afterRun(..., lymtemp.Remove)` at `internal/testkit/tmuxkit/tmuxkit.go:143/155`, or gatecli's TestMain), and a later process's `Root.Sweep` already removes a leftover via `removeTreeMakingWritable` (`internal/lymtemp/root.go:58`).
   - Fix: revert the `lymtemp/run.go` and `lymtemp/doc.go` hunks; open the shared cache directory's read-only dirs in test-only code before the gatecli test binary's run directory is removed.

No decision is left unbuilt. Commit message (`5a0f2ac19`) carries no `Pattern-Departure:` trailer.

No tool calls made — the inherited context held everything this lens needed. No throwaway repositories created.
