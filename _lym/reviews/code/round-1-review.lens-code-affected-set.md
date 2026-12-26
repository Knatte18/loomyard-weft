```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set per change**

1. **`Tier.Scoper` / `Tier.Build` decoding, checks and defaults**
   - Covered: `decodeConfig`, `CheckDirs`, `WithDefaultDir`, `template.yaml`, `gateslot/doc.go`, `docs/languages.md`, `docs/overview.md` and `pattern/PATTERN-language-table.md`.
2. **`TiersValue` output (languages line, language per tier)**
   - Readers are `weaverengine/run.go:511` and `loomcli/wiring.go:546`. They fill `{{.gate_tiers}}` in `loom-block-plan-cards.md`, `loom-rubric-plan-review.md` and `weaver-template-batch.md`.
   - Covered: each stencil prints the value whole and describes no line shape that changed. `loom-template-plan.md:9`, "renders it as none", still holds. The "language:" line that `loom-block-plan-overview.md:15` relies on is unchanged.
3. **Build names `build of tierN`, `BuildTimeoutLine`, `TimeoutKeyName`**
   - Covered: `FindTierTimeout` and `verifytree/verify.go:679-690` handle the new name.
   - Covered: `reportRunTier` (`runlog.go:781`) reads no tier from a `build of tier3 (...)` header.
   - Covered: `FailedTier` and `buildSummaryPattern` still match, because the `build before tierN` line is unchanged.
   - Covered: `loomshed/verifybudget.go` passes the labels through as text.
4. **More than one build record per call**
   - Covered: `report.go:309` adds up builds, and `detachwait.go:105,121` and `hubview/gateruns.go:318` skip build records.
   - Covered: record file names cannot collide, because `writeRecord` takes its stamp from `runRecordStamps.next` (`run.go:884`).
5. **Build choice per tier: call, farm key, fingerprint, red-first**
   - Code callers and package docs are covered.
   - The operator guides are not (findings 1 and 2).
6. **Another language's tier runs whole, with the hub's extras dropped**
   - Covered: `gatecli/doc.go`, `docs/languages.md` and `docs/overview.md:1781`.
   - Not covered: `docs/overview.md:1815` (finding 3).
7. **Red-first keeps only tiers of the hub's language**
   - Covered: the command help, `redfirstdoc.go`, `docs/overview.md:1781`, and `darn-fragment-bug-entry.md:17`, which is still true.
8. **`unusedimports.Step.Builds` / `Build`**
   - Covered: its only caller is `loomcli/formatstep.go`; the tests, package docs and `docs/dotnet-hub.md` are updated. `internal/loomshed/formatstep.go` takes only the finished step, so it needs no change.
9. **PATTERN changes and commit messages**
   - Covered: the declared PATTERN change landed. I found no departure or loosened check that needs a trailer.

**Findings**

1. **LOW, `consistency`, `docs/dotnet-hub.md:100`**
   - The guide's build section still describes one build per call, which the diff makes false.
   - Line 100 says "`gate.build` is the one build a call runs for every tier with `shared_build`". The section then says "A failed or timed-out build fails every opted-in tier of the call without running its command."
   - A tier may now hold its own `gate.tiers.&lt;tier&gt;.build`. Each distinct step runs once, and a failure blocks only the tiers with that step (`internal/gatecli/build.go`, `buildOutcome` and `buildPlan`).
   - The diff edits this file but only adds the unused-imports paragraph after line 186.
   - Fix: say that `gate.build` is the step of every tier without one of its own, and limit the failure sentence to tiers with that step.

2. **LOW, `consistency`, `docs/gate-farm.md:1123`**
   - The farm guide still says a call has one hub build: "The call's first such run there runs the hub's build first, and the farm keeps the tree a passing build left, so the call's later runs there skip the build".
   - `farmBuild` now sends the tier's own step (`internal/gatecli/farmroute.go`), and `farmBuildKey` keeps each distinct step under its own key (`internal/gatecli/build.go`). A later run with another build therefore does not skip it.
   - The same stale wording is in the comment on `farmBuildStep`, `internal/gatecli/farmattempt.go:264`: "is the hub's build as a farm run runs it".
   - The red-first sections of `docs/python-hub.md:146-149` and `docs/typescript-hub.md:177-180` also name `gate.build` alone. `ensurePackages` now runs every distinct build of the chosen tiers.
   - Fix: name the tier's build step in each place.

3. **NIT, `consistency`, `docs/overview.md:1815`**
   - The sentence "A repository that holds no code of the hub's language yet gives a tier nothing to run, so the tier passes and says so" now holds only for tiers of the hub's language.
   - `withoutHubExtras` clears `noCode` for any other tier, which then runs whole (`internal/gatecli/tierlanguage.go:105-108`, `internal/gatecli/tiers.go:220-228`).
   - The diff edits the lines just above it.
   - Fix: write "gives a tier of that language nothing to run".

**Tool calls (6)**

1. `runlog.go` spans and a grep for readers of build names and labels: the parsers of the changed messages were not in the manifest.
2. Diff stat and a grep of docs, stencils and recipes for tier and language wording: the stencils that carry `gate_tiers` were not listed.
3. Users of `RunRecord.Build` and the build sections of the hub guides: neither had been read.
4. `report.go`, `detachwait.go` and the stencil text around `{{.gate_tiers}}`: these read the changed records and value.
5. Failure-report readers in `runlog.go` and wording about failed builds: needed to check the new `build of tierN` labels.
6. `reportRunTier`, `FailedTier`, `verifybudget.go`, `writeRecord`, the `docs/overview.md` span and the `docs/dotnet-hub.md` diff: needed to confirm label parsing, unique record names and which doc lines changed.

I created no throwaway repository.
