```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked every changed signature, output, key and behaviour against the code, docs, stencils and rules that call it or describe it.

**Per change: the set I found, covered or not**
- **Triage record API moved from `boardengine` to `triageagent`** (`ReadTriageRecord`, `StartTriageRecord` and `RemoveTriageRecord` removed; `TriageRecord` loses its JSON tags and gains `Ended`).
  - Callers in `boardcli/triagelisting.go`, `retrocli/cli.go`, `dobbyengine` and the tests are all updated, and no Go reference to the removed names is left. Covered.
  - `boardengine/doc.go` and `triageguard_test.go` gain the ended row. Covered.
  - `PATTERN-sole-parsers` gains its entry. Covered.
- **`dobbyengine.TriageAgentPrompt`, `TriageAgentSpec`, `TriageAgentRole` and `TriageAgentState` moved or removed.**
  - The `shuttleparity` producer is updated. Covered.
  - The header comment of `contracts/stencils/beam/beam-template-triage-agent.md:6` still names "internal/dobbyengine's TriageAgentPrompt". Not covered: finding 2.
- **`triageReleases` renamed to `TriageReleases`.** Its call sites are updated, but two doc comments still use the old name (`dobbyengine/triage.go:427` and `:640`). Not covered: finding 3.
- **`TriageAgentDeps.Resolve` replaced by `Start`.**
  - `beamcli/dobbyagents.go`, `dobbytriage.go` (the `dirs` parameter is gone), `dobbydeps.go` and `dobbyintake_integration_test.go` are updated. Covered.
  - `beamcli/doc.go` and `dobbyengine/doc.go` are updated. Covered.
- **`autonomyengine.Deps.Board` and `Deps.Beam` replaced by `ReleaseOffers`.**
  - `beamcli/dobbyautonomy.go`, `module_test.go`, `module_quiet_test.go` and `release_test.go` are updated. Covered.
  - `autonomyengine/doc.go` and the overview are updated. Covered.
- **The offer record changes from a digest to a revised key.** The field keeps the JSON key `fingerprint`, as `release.go:33` intends. But the doc comments of `relayRecord.Offered` and `relayRecord.Pending` (`autonomyengine/relay.go:63-66`) still say each value is "the fingerprint of its entries" and that an offer goes out again "once one of its entries changes". Not covered: finding 4.
- **New verb `lym board triage start`.**
  - `boardcli/cli.go` (group and PreRunE), `boardcli/doc.go`, `payload_test.go`, `docs/overview.md` and `beamcli/doc.go` are updated. Covered.
  - `refuseUnknownKey` is now called for the nested note keys too. Covered.
- **New verb `lym board release-offers`.** `cli.go`, `doc.go` and the overview are updated. Covered.
- **New child-process helper `beamcli/lymchild.go` `runLymVerb`.** Checked against `PATTERN-child-processes`: it is resolved through `selfexec.LymBinary`, waited on, and its spawn is logged at Info. It does not log the child's end, though it waits for it: finding 1.
- **The dobbyengine import allowlist** gains `internal/triageagent`. Covered.
- **`hubgeom.TriageAgentDirPath`** is new and used by `triagestart.go`. Its name constant stays in `dobbyengine`, as `dobbygeom.go:76` already did before this change. Covered.
- **Commit messages and departures:** the range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The two `fix:` commits only adjust payload-key handling and a test. Nothing is missing.
- **Declared PATTERN changes:** the directive declares none.

**Findings**

1. **BLOCKING · design · `internal/beamcli/lymchild.go:28-35`**
   - `runLymVerb` waits on its child (`command.Run()`) but never logs the child's end: no exit code, no duration, no Info line after `Run`. Only the spawn is logged (`logger.Info("beamcli: running a lym child", …)`).
   - This breaks `PATTERN-child-processes` → Spawn observability: "logs its teardown wherever it waits for one" (`pattern/PATTERN-child-processes.md`, the Rule line and the paragraph after it).
2. **LOW · consistency · `contracts/stencils/beam/beam-template-triage-agent.md:6`**
   - The stencil header says it is filled via "internal/dobbyengine's TriageAgentPrompt". That function moved to `triageagent.Prompt` and no longer exists.
3. **NIT · consistency · `internal/dobbyengine/triage.go:427` and `:640`**
   - Two doc comments still name `triageReleases`. The diff renamed it `TriageReleases` (`triage.go:208`), so a rename search misses these comments.
4. **LOW · consistency · `internal/autonomyengine/relay.go:63-66`**
   - The doc comments of `Offered` and `Pending` still describe the value as the fingerprint of the offer's entries, re-offered once any entry changes.
   - The diff makes that value the revised key (`revisedKey` in `release.go`; `pendingOffer.Revised` at `release.go:31-33`), re-offered only once an entry's `revised` changes.

I created no throwaway repositories.

Tool calls:
1. Grepped the repository for the removed or renamed symbols and stale fingerprint or triage-record wording, because my context held only the diff and not the rest of the code, stencils and docs.
2. Grepped the two files that hit for the lines that matched, and read `relay.go:58-70`, because my context did not hold those lines.
