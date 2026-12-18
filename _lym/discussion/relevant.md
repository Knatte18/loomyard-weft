# Relevant files

- `docs/research/tent-grants-by-tool-query.md` — the study this design acts on, whose preamble D12 updates
- `internal/tenting/agentpolicy/grants.yaml` — the shipped policy every decision changes
- `internal/tenting/agentpolicy_test.go` `TestAgentPolicy_MatchesTenterLymAgentTestData` — holds lym's policy equal to tenter's fixture
- `internal/tenting/tenting.go` `ForAgent`, `CodeRunConfinement` — fills placeholders, creates the Go caches and builds the start
- `internal/tenting/missinglayer.go` `MissingLayer` — reads tenter's missing-layer refusal, beside which D10's refusal goes
- `internal/gatecli/tenting.go` — the nested gate call's confinement
- `internal/shuttleengine/tenter.go` — the session launch's tenter wrapping and check start
- `internal/shuttleengine/codexengine/template.yaml` — the Codex engine's writable roots naming the machine-wide agent caches
- `internal/langtable/languages.yaml` — the language rows that gain a tent block
- `internal/hubgeom/hubgeom.go` — session settings and their `~/` expansion, which reach only agent panes
- `internal/lymdirs/dirs.go` — where the agent cache's path is named
- `docs/overview.md` — describes the tent's TMPDIR and Go caches today
- `docs/research/area-trial-sandboxes-round-3.md` — the missing namespaces layer seen on Neve
- `docs/research/README.md` — the study's index entry
- `pattern/PATTERN-tent-exits.md` — the tent's exits the design keeps
- `pattern/PATTERN-research-preamble.md` — the preamble rule for D12
