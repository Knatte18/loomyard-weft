```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F11's fix covers every ratchet-listed file card 7 changes. Result: no findings.

- **Ratchet files card 7 edits:**
  - `internal/sheddriver/drive.go`: `Deps` is declared there at line 107.
  - `internal/loomcli/wiring.go`: `loomCLI.wire` is at line 621.
  - `internal/beamcli/dobbydeps.go`: `readLevel` and `readLevelInTick` are at lines 171 and 185, and `dobbyAutonomy` also appears there.
  - The File length paragraph now names all three.
- **Other ratchet-listed files that matched my symbol grep:**
  - `internal/battencli/wire.go` holds `battenCLI.wire`, which the card does not list. The card lists `driverDepsFor`, which is in `internal/battencli/drive.go` (680 lines, not ratchet-listed).
  - `internal/loomcli/decision.go` holds `decisionState.preRun`, not the card's `circlingState.preRun`, which is in `circling.go` (850 lines).
  - Neither file is touched.
- **Other card-7 sites:** the `goDriver` methods are in `internal/sheddriver/stopidentity.go` (326 lines, not listed). `autonomyengine`, `arbiterstop`, `hubgeom`, `circling.go` and `beamcli/dobbyautonomy.go` are all under the 1000-line cap and not listed.
- **Unchanged-signature callers:** files that call `hubgeom.Autonomy*` but are not listed in the card, such as `slackcli/wiring.go`, `orchcli/notify.go` and `reedcli/barpush.go`, stay unchanged. `Autonomy` and `AutonomyQuietly` keep their result shapes. None of those files is on the ratchet.
- **Route claim:** `internal/beamcli/dobbyevents.go` is 65 lines and holds `runAutonomyStamps.readLevelOrError` at line 45. It is in package beamcli, so placing `runAutonomyStamps.reading` there holds. It is not on the ratchet, so adding a method there needs no entry.

Calls made:
1. Read `cmd/lym/filelength_test.go` lines 15-120, because the ratchet map was not in my context.
2. Grep for the card's edited function names across `internal`, with line counts, to find which files hold them.
3. Grep in the ratchet-listed files that matched, and in `internal/battencli`, to tell which receiver each match belonged to.
4. Grep for `goDriver` methods, `driveHaltRun` and `Deps` declarations, plus line counts of files that call `hubgeom.Autonomy*`.

I made no further calls. I created no throwaway repositories.
