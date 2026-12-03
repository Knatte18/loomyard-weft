---
dispositions:
  - id: F17
    disposition: fixed-differently
    reason: "Kept the refusal and dropped the TestArea subtest and its Edit line as proposed, but did not write the proposed reaching inputs (area file with no registry entry, unopenable state directory): card 22's registry-only `creelcli.hubGeometry` for an area hub stops the outbound worker at `hubs.Geometry` (internal/creelengine/outbound.go:337-341) before `Startable`, as today's inside branch already does (internal/creelcli/hubdirectory.go:197-203). Card 18 and the overview now call the refusal a fail-loud wiring guard behind `Startable`, that geometry and `RootCheck`, with no reaching test."
  - id: F18
    disposition: fixed
---

## Changes

- **F17** (fixed differently), `_lym/plan/18-spawn-site-refusals.md` and `_lym/plan/00-overview.md`:
  - Dropped `plan:internal/areacli_test#TestArea` from card 18's **Edit:** and deleted its `Tests:` paragraph.
  - Replaced the outbound-worker reachability claim. The refusal is now a fail-loud wiring guard like `DobbyStart`'s. The outbound worker is closed by `hubDirectory.Startable` (pinned by `TestHubDirectory`'s Startable row) and by card 22's registry-only `hubGeometry`. The client paths (`hubClient`, `newGoClient`) are closed by `RootCheck`.
  - Rewrote the overview's `### Decision: tests` clause to match.
  - Changed its `TestArea` list from "cards 14 to 18" to "cards 14 to 17", since card 18 no longer widens `TestArea`.
  - The reviewer proposed naming two inputs that reach the refusal. I did not, because the self-check showed neither reaches it under card 22's plan.
- **F18** (fixed), `_lym/plan/22-area-slack-records.md`:
  - Added `internal/testkit/envkit#nilLegal` under **Edit:**.
  - Named the field `OpenLayer *func(path string) (*os.File, error)`. A pointer keeps `Dirs` comparable, as `Local` does.
  - Stated that `nilLegal` gains the row `ConfigDirs.OpenLayer`.
- `lym loom validate-plan` passes after the edits (`ok: true`, informational findings only).
- No test was added or changed, so nothing was red-checked.

## Self-check

The four lens reports were saved after I acted on the fix-proposal findings, not before.

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal, MEDIUM: card 18's named inputs do not reach `spawnDaemon` through the outbound worker under card 22's registry-only `hubGeometry`. Fixed with my own change: card 18 calls the refusal a fail-loud wiring guard with no reaching input. I did not take the fork's other option, a `hubGeometry` fallback, because it would reopen the Bolt-record read card 22 removes.
- fix-proposal, LOW: card 18 framed `Startable` as the only gate, but the client paths `hubClient` and `newGoClient` also reach `seam.spawn`. Fixed with my own change: card 18 now names `RootCheck` as the gate on those paths.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
