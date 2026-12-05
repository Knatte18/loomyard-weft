```yaml
lens: code-affected-set
outcome: reported
```

Task: list everything the diff's changes force outside the lines it touches, and report each member the diff leaves wrong (code-affected-set lens).

**Per change: what it reaches, and whether that is covered**

1. **The area-on rule: area file and `area.enabled` together, or a process in a scope** (`areaengine.AreaOn`, `Proc.IsAreaHub` now taking the hub path).
   - Covered: `IsAreaHub` callers (`areacli/hub.go`, `hubgeom/areaboot.go`, `hubregistry.areaOff`), `HubRefusal`, `docs/overview.md:1070`, the doc comments in `areaengine/doc.go`, `areacli/doc.go`, `areacli/hub.go` and `hubgeom/doc.go`, the `hubregistry.IsAreaHub` comment, and every test fixture that writes an area file (areacli, creelcli, hubgeom, hubregistry, `cmd/lym`).
   - Not covered:
     - `internal/hubregistry/doc.go:17` still says the entry stays while the area file exists.
     - `internal/hubregistry/doc.go:19` still says "Outside an area nothing under an area hub is read". `areaOff` now reads the hub's `_bolt/_lym/config/area.yaml`.
     - The comment at `internal/creelcli/cli_test.go:560` still names only the area file.
   - `internal/reedcli/attachhost_test.go:49` writes an area file with no switch. It tests flag refusals of an exempt verb, so it needs nothing.
2. **The new hub-wide `area` config module, loaded through `configengine.LoadOrTemplate`.**
   - Covered: the configreg registry row, the expected list in `configreg_test`, the `configcli` Long text (its list is derived), and the overview tree line.
   - Not covered: `cmd/lym/configstrictness_test.go:45-68`, `configStrictnessDegradingSet`, lacks `internal/areaengine`. `pattern/PATTERN-config-layers.md:110`, the degrading-callers list, lacks `areaengine` too.
   - Not covered: `pattern/PATTERN-config-layers.md:66-67` says "no hub layer holds an area setting". The diff adds exactly such a hub layer. It updates neither the rule nor its background, and no commit carries a `Pattern-Departure:` trailer.
3. **`OpenRegularBeneath` moves from slackengine to areaengine.**
   - Covered: `slackcli/wiring.go` (both sites), `slackengine/forwarding.go`, and the `areaengine` doc list. No reference to `slackengine.OpenRegularBeneath` is left.
4. **The refusal text of `lym area init`.** The new message is "already has the area file". The old `areacli/init.go:80` text ("already an area hub") is still reachable when the switch is on. Covered: `cli_test` asserts the new text. Nothing else asserts the old one.
5. **`reportHubWrite` takes a `configreg.Module`, and the `notice` field.** Covered: its only two callers, `setHubWide` and `editHubWide`. `--unset` goes through `configengine.Unset` (`configcli.go:243`) and does not reach `reportHubWrite`, so an unset of `area.enabled` prints no notice. The handler should weigh this against the entry's "which the verb says".
6. **Commit messages and departures.** No `Pattern-Departure:` trailer exists in the range. So nothing excuses the two PATTERN-config-layers gaps.

**Findings**

- **BLOCKING · design** · `internal/areaengine/config.go:93` (`LoadConfig` calls `configengine.LoadOrTemplate`).
  - Summary: `internal/areaengine` is a new degrading caller, but it is missing from `configStrictnessDegradingSet` and from the Strictness list in `PATTERN-config-layers`.
  - Evidence: `cmd/lym/configstrictness_test.go:45-68`; `pattern/PATTERN-config-layers.md:110`. The handler's run of `TestConfigStrictness_PinnedCallSiteSets` failed with "matching call found but not pinned: internal/areaengine". That guard is `//lym:only parent-align finalize`, so the task gates never ran it.
  - Fix: add `internal/areaengine` to both.
- **BLOCKING · decision** · `pattern/PATTERN-config-layers.md:66-67`.
  - Summary: the rule says "no hub layer holds an area setting", and the diff adds the hub-wide `area` module with `area.enabled`.
  - Evidence: the diff hunks in `internal/configreg/configreg.go` and `internal/areaengine/config.go`; there is no PATTERN diff and no `Pattern-Departure:` trailer.
  - Fix: the parent declares a change to that background bullet that admits the area switch, and the diff lands it.
- **MEDIUM · consistency** · `internal/hubregistry/doc.go:17-19`.
  - Summary: the package doc still keeps a registry entry while the area file exists, and still claims nothing under an area hub is read outside an area. `areaOff` now requires the switch and reads the hub's board `area.yaml`.
  - Evidence: `internal/hubregistry/doc.go:17,19`; `internal/hubregistry/hubregistry.go:119-125`.
- **NIT · consistency** · `internal/creelcli/cli_test.go:560`.
  - Summary: the comment says the registry lists an area hub "only while its area file exists". The line added below it names the switch, so the two disagree.
  - Evidence: `internal/creelcli/cli_test.go:560,573`.

**Tool calls**

1. A grep for stale wording of the old area-on rule and the old opener name across Go, md and yaml. The manifest held no search of docs, comments or rule documents outside the diff.
2. A read of `internal/hubregistry/doc.go:12-22`, plus a grep of `pattern/`, `PATTERN.md`, `contracts` and `plugins` for "area file". The first grep's hit at line 17 needed its surrounding claims, and the rule documents were not in the manifest.

I created no throwaway repository.
