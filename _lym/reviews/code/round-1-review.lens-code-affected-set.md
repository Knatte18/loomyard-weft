```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, I found everything that reads, asserts or describes it, and checked whether the diff leaves any of those wrong.

**Per change, the set found and whether it is covered:**

1. `coverStall` in `internal/dobbyengine/knockoff.go:414-430`: a chased stall under a wait now covers no stall.
   - Caller: `knockOffRun` (`knockoff.go:401`) only. It also skips a stall that a wait names directly through `chaseWaitStands`. That still holds, so it is covered.
   - Its own doc comment (`knockoff.go:409-413`), the file header (`knockoff.go:8-9`) and `doc.go:410-411` are all updated in the diff. Covered.
   - Stencils and help that describe what a wait does:
     - `contracts/orchrole/role-chases.md:23-28` says "the stall stays quiet until then".
     - `contracts/stencils/autonomy/autonomy-kind-chase.md:4` gives the command only.
     - The `chase-wait` Long help (`internal/beamcli/chasewait.go:33-41`) says "the stall <stall-key> ... is neither chased again nor posted".
     - `docs/overview.md:1118` says a wait "keeps that stall quiet".
     All of these describe a wait quieting only its own stall, which matches the new behaviour. None claimed the old cover-silencing. Covered.
   - Tests that use a wait: `TestKnockOffs_ChaseWait` subtests (`knockoff_test.go:1328`, `1390`, `1409`). The rewritten subtest is the one that asserts this behaviour. The other two (wait quiets the chased stall itself; wait refused on a stall not yet chased) are unaffected. Covered.
   - Research study `docs/research/stall-watch-holes.md` (preamble outcome) and its index entry `docs/research/README.md:51` say stalls are "quieted only by a wait the orch sets". Still true. The change acts on the landing's open concerns, not the study's conclusions, so `PATTERN-research-preamble` asks for no update. Covered.
   - `StallState.CoveredAt`/`LiftedAt` field docs (`knockoff.go:268-273`) are unchanged and still accurate. Covered.
2. `TestKnockOffs_ChaseWait` rewritten as a table. Helpers `stoppedAt`, `newStallHarness` and `chaseKeys` are used as they are defined. No other test references the renamed subtest. Covered.
3. The `beam.halt_chase_min` text in `internal/dobbyengine/template.yaml:20`.
   - No other copy of this text exists in the repository; I searched for distinctive phrases.
   - `docs/hub-view.md:419`, `docs/design/gui/spec.md:111` and `docs/overview.md:1189` name the key without restating its meaning, so they stay correct.
   - The new clause matches `readPauseStall` (`pausestall.go:24`: opens once the lym pause has stood the quiet window of awake time) and `doc.go:415-417` (chased `beam.halt_chase_min` later).
   - Only the description text changed, not the setting's meaning, so `PATTERN-config-layers` needs no reinterpretation. Covered.
4. Commit message `f1cc50d`:
   - Its `Root-Cause:` trailer names the defect in `coverStall` that the diff removes.
   - There is no `Pattern-Departure:` trailer, and none is needed.
   - There is no `Loosened-Check:` trailer, and none is needed: the new rows compare the exact full list of chase keys, as the base test did.
   - No PATTERN changes are declared. Covered.

**Findings:** none.

**Tool calls:**
1. Searched for prose describing a wait's cover: the manifest held no search of docs or stencils for this behaviour.
2. Read the chase lines in `role-chases.md`, `autonomy-kind-chase.md`, mentions of `halt_chase_min`/`chase-wait` in docs, and the wait tests: the manifest held only grep hits for these, not their text.
3. Searched for other copies of the `halt_chase_min` template text and the `chase-wait` verb help: needed to rule out a second copy of the changed text.
4. Read the Long help of the `chase-wait` verb (`chasewait.go:33-50`): it describes what a wait does and was not in my context.
5. Read the `stall-watch-holes` study preamble and its README index entry: needed to check the `PATTERN-research-preamble` duty for a study whose outcome describes waits.

I created no throwaway repository.
