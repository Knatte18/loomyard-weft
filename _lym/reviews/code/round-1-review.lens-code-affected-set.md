```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, what the diff forces outside its own lines, and which of those places it leaves wrong.

**Per change, the set found and whether the diff covers it:**

- **New key `beam.hub_max_runs`** (`HubMaxRunsKey`, `Config.HubMaxRuns`, template, `ConfigSpec` category):
  - Covered: `LoadConfig` negative check; `config_test` defaults and row; `BoardSettingKeys`; key names built from the constant in battencli, beamcli, hubgeom and starts (PATTERN-config-key-names holds).
  - Not covered: the category under PATTERN-config-layers is wrong (F1).
  - Not covered: `TestModules_EveryTemplateKeyClassified` passes either way.
  - Not covered: no `boardrefresh_integration_test` row writes the key. That gap belongs to the tests lens.
- **`dobbyParentRuns` split out into `battenRunsWhere`**: both callers, `DobbyRuns` and `HubSlots`, are consistent. Covered.
- **`HubSlots` and its use in `Deps.HubSlots`, `hubDobbyDepsStarting` and `DobbyViewReader.Read`**:
  - Covered: the wiring in `beamcli/dobbydeps.go`; doc text in `loop.go` and `dobbyengine/doc.go`.
  - Not covered: the "same slot rule" claim does not hold against `drivePasses`, which drops runs in state done (F2).
- **`View.HubMaxRuns`, `WaitingTask.AtHubMaxRuns` and `Ready()`**:
  - Covered: `overviewdobby.go` (`DobbyLines`, `dobbyTaskWait`); `beamcli` status `Long` help.
  - Not covered: the `battencli/cli.go` package doc that lists the header and the wait reasons (F3); the `View` type doc (F4).
  - No stencil or spec reads `at_max_runs` (grep found only Go files and a research tsv).
- **Front task starting past the hub cap**:
  - Covered: `starts.go` doc; `BuildView` doc.
  - `docs/overview.md:881` names only `beam.max_runs`. It is incomplete but not false, so it is not a finding.
- **README hub line `Hub max runs`, `HubSettings.MaxRuns`, `readHubSettings`**:
  - Covered: `boardengine/doc.go`; `hubgeom/doc.go`; `docs/overview.md:503`; `TestBeamModes`.
  - The wording at `docs/overview.md:503` is loose (F5).
- **Commit messages**: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. There are no loosened assertions; the hubgeom failed-read test only adds an expectation. Nothing to judge.
- **Declared PATTERN changes**: the directive declares none, so there is no finding.

**Findings:**

- **F1 — BLOCKING, design, `internal/dobbyengine/config.go:139`**
  - Summary: `HubMaxRunsKey` is classified `CategoryNone`, but PATTERN-config-layers' Machine category covers it.
  - Evidence: `pattern/PATTERN-config-layers.md` Categories → Machine: "It is a bound on a resource every worktree of the hub on that machine shares".
  - Its own docs make it that kind of key: config.go:110 "on this machine"; the template comment; the summary's "Counted per machine… as the gate slots the cap protects are per machine too".
  - The sibling `gate.slots` is `CategoryMachine` (`internal/gateslot/config.go:172`).
  - Consequence: the key stays open to the local layer and has no machine layer, because beam has no Machine key. The change description's claim that the cap resolves over "(hub, machine and prime layers)" is therefore false.
- **F2 — MEDIUM, design, `internal/battencli/dobbyreads.go:122-167`**
  - Summary: `HubSlots` counts other dobbies' runs whose batten state is done, which the driving dobby itself drops from its count.
  - The owning dobby's `drivePasses` drops a run in state done unless a pass is in flight (`internal/dobbyengine/passes.go:218-221`). `BuildView` does the same (`view.go:118`).
  - `HubSlots` keeps every run whose entry is not done or gone. A done run behind a released entry, which `DobbyTasks` handles at `dobbyreads.go:568`, therefore fills a hub slot no dobby is using.
  - The doc's "under the same slot rule" (`dobbyengine/doc.go:73-74`, as the diff adds it) and the change description both claim otherwise.
- **F3 — LOW, consistency, `internal/battencli/cli.go:59,69`**
  - Summary: the package doc that lists the dobby header ("with its `beam.max_runs`") and the full list of `waits on` reasons ("…; and `beam.max_runs`") now leaves out `beam.hub_max_runs`. The diff adds both to `DobbyLines`.
- **F4 — NIT, consistency, `internal/dobbyengine/view.go:12`**
  - Summary: the `View` doc still reads "whether it is alive and its beam.max_runs", while the type now also carries `HubMaxRuns`.
- **F5 — NIT, consistency, `docs/overview.md:503`**
  - Summary: "max runs across every beam" understates the cap, which counts the prime's runs too and is per machine (`config.go:99`, `template.yaml:2`).

**Tool calls:**

1. A grep for `at_max_runs`/`AtMaxRuns` readers, non-Go mentions of `max_runs`, and "gate slots" mentions. The manifest had no search of stencils, docs or fixtures that read the view fields or the hub-line label.
2. A read of the `internal/configcli/boardrefresh_integration_test.go` table. The manifest found no test of the refresh on a key write.
3. A grep of `docs/overview.md` for start-hold prose, and a check that `TestModules_EveryTemplateKeyClassified` exists. These checked the docs and the classification rule against the new key.
