```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: find everything outside the touched lines that the diff's changes leave wrong.

**Per change, the set found and whether it is covered**

1. **`farmBar` NoFarm bar now excepts an upkeep call, with a reworded bar message.**
   - `internal/gatecli/farmroute_test.go` asserts the message: covered.
   - `farmdoc.go`, `farmroute.go` farmBar doc and `gateslot.Tier.NoFarm` doc: covered.
   - `docs/gate-farm.md`: covered.
   - `internal/gateslot/doc.go:159` (key doc): **not covered**.
   - `internal/gateslot/template.yaml:17` (`farm` key description): **not covered**.
   - No other reader of the message string exists, per a grep of `which only the call's own`.
2. **`gateHost` returns farm for an upkeep call with no `--host`, ignoring `beam.gate_host`.**
   - `farmdoc.go` and the `gateHost` doc: covered.
   - `asksForFarm` doc: covered.
   - `docs/gate-farm.md`: covered.
   - `internal/gatecli/cli.go:225` (`testRequest.host` field doc, "Empty reads beam.gate_host in the hub's own worktree with the farm on"): **not covered**.
   - `internal/dobbyengine/template.yaml:13` (`gate_host` comment, "lym gate test --host overrides it for one call"): **not covered**.
   - `internal/beamsetting/beamsetting.go:48-56` value docs: still true.
   - `internal/boardcli/cli.go:736` and `internal/dobbyengine/doc.go:341`: still true.
   - `cli.go:153` flag help: still true.
3. **`farmRerunCause` gains `toolSkipsStand`, so an upkeep pass with missing-program skips stands on the farm.**
   - Callers `runFarm` and `farmroute_test.go`: covered.
   - `farmdoc.go:154` and the `runFarm` doc: covered.
   - `docs/gate-farm.md`: covered.
   - Downstream `report` → `toolSkipLine` output (`farmroute.go:423-432`): **left wrong**. The line on such a standing upkeep pass says "so its pass is not carried; way forward: re-run the same command with --host local".
   - Board-tidy upkeep stencil `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md`, which is the upkeep call's only reader: no rule for that line. **Not covered.**
   - Green carry (`run.go:662`, `toolSkipped`): still consistent; the pass is not carried.
4. **Rule documents.**
   - PATTERN.md has no entry on placement rules. `PATTERN-gate-farm` covers route and isolation only, so it is unaffected.
   - No declared PATTERN changes, so nothing is owed.
   - Commits carry no trailers, and none is needed.

**Findings**

- **MEDIUM**, design.
  - Location: `internal/gatecli/farmroute.go:423` (`toolSkipLine`), with `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:5`.
  - Summary: on an upkeep call whose farm pass stands with missing-program skips, the call's output still gives "way forward: re-run the same command with --host local". The board-tidy agent runs that upkeep call. It follows way-forward lines and its stencil says nothing about skip lines, so it is invited to rerun the upkeep tiers on the hub's machine. That defeats the change, and it contradicts `docs/gate-farm.md:145` ("is not run again on the hub's machine").
  - Evidence: `farmroute.go:426,432`; `run.go:787-788`; `farmroute.go:338`; stencil lines 5–15.
- **MEDIUM**, consistency.
  - Location: `internal/gateslot/template.yaml:17`.
  - Summary: the shipped config template still says the `farm` key "false keeps the tier's runs on the calling machine whatever beam.gate_host says, while a call's --host farm still sends them to the farm". The upkeep key now also overrides it. Operators read this file to learn what the key means.
  - Evidence: `template.yaml:17` vs `farmroute.go:159`.
- **LOW**, consistency.
  - Location: `internal/gateslot/doc.go:159`.
  - Summary: the package doc still says `gate.tiers.&lt;tier&gt;.farm: false` "keeps its runs off the farm unless a call's own host names the farm", which is now wrong for an upkeep call.
  - Evidence: `doc.go:159`.
- **LOW**, consistency.
  - Location: `internal/dobbyengine/template.yaml:13`.
  - Summary: the `gate_host` comment names only `lym gate test --host` as overriding the setting for one call. An upkeep call with no `--host` now ignores it too.
  - Evidence: `template.yaml:13` vs `farmroute.go:258-260`.
- **LOW**, consistency.
  - Location: `internal/gatecli/cli.go:225`.
  - Summary: the `testRequest.host` field doc says "Empty reads beam.gate_host in the hub's own worktree with the farm on". An empty host on an upkeep call now reads no setting and places as farm.
  - Evidence: `cli.go:225` vs `farmroute.go:254-260`.

**Tool calls**

1. Grepped the bar message and the `farm: false` / `gate_host` mentions across code, docs and patterns, to find readers outside the manifest.
2. Grepped the `gate_host` docs in beamsetting, dobbyengine and boardcli, plus a first stencil search, to check readers of the setting's meaning.
3. Grepped the bar message's wording again across contracts, to look for stencil readers.
4. Listed the upkeep stencils under `contracts/`, since the manifest held no stencil.
5. Read `beam-fragment-board-tidy-upkeep.md`, the upkeep call's consumer, to judge how it handles the skip line.
6. Not used.

No throwaway repositories created.
