```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to a decision and each decision to the changes that build it.

**Changes → decision**

| Change | Traces to |
|---|---|
| `go.mod` and `go.sum` to tenter v0.16.0 | D1; answerer entry 2026-12-19 (card 2) |
| `agentpolicy/grants.yaml` taken from the fixture (only comments differ) | D1, D4, D7, D8, D10, D11, D6 toolchain grants; answerer entry for `session_bytes` |
| `langtable` tent block: type, parse, rows, tests, `doc.go`, `docs/languages.md` | D5 (card 1); NuGet entry |
| `lymdirs.AgentCacheRoot`, `agentcache.go` (path, creation, link check) | D4 (card 2) |
| `CreateGoCaches` replaced by `CreateAgentCache`; `createGoCachesAhead` | D4 |
| `home` seam through `ForAgent`, `AgentConfinement`, `tentConfinement`; callers and tests in `claudecli`, `creelcli`, `shuttleengine` | forced by D4 |
| Old-policy refusal, `ErrNeedsOperator`, `markOperatorStep` | D13, D4 (cards 2, 3) |
| `RequiredLayerMissing` and the `refusedStart` ways forward | D10 (card 3) |
| `tentSettings`, `TentNames`, the drop in `LineWithEnv` | D5, D2 (card 4) |
| D2 assertions in the hub policy test | D2 |
| `ResolvedPath`, `OuterPath`, `sessionPath` and `revivalPath` split | D6 (card 5) |
| `NodeConfigFiles`, probe, `nodeConfigRefusal` with its operator mark | D6 (card 6 asks for the mark) |
| Codex `readyHome` root, `template.yaml`, `doc.go`, tests | D4 (card 7) |
| `skipUnenforced` removed, new skip in `confineTaskStart`, broker smoke skip and fitted policy | forced by D10 and D11 |
| `docs/overview.md`, `shuttleengine/doc.go`, `docs/typescript-hub.md` | forced by D2, D4–D6, D10, D13; D12 |
| `docs/tenter-network.md`, study preamble, research index | D9, D12 (card 8) |
| `PATTERN-sole-parsers.md`, `PATTERN-tent-exits.md` | forced by D4 and D6 |

No change traces to none.

**Decisions → changes**

| Decision | Built by |
|---|---|
| D1 | tenter bump and policy copy |
| D2 | tent settings in nested starts, hub policy test assertions |
| D3 | literal default paths in the policy; no tool query added |
| D4 | agent cache, link refusal, early creation, Codex root, template |
| D5 | tent blocks, `tentSettings`, `TentNames` |
| D6 | toolchain grants, resolved `PATH`, npmrc probe |
| D7, D8, D11 | policy copy |
| D9 | `docs/tenter-network.md` (budgets changed only as the answerer entry says) |
| D10 | `required: true`, `refusedStart` |
| D12 | preamble, index, overview, network doc |
| D13 | old-policy refusal and mark |
| Arbiter: one landing change | the whole branch |
| Arbiter: NuGet placement | `dotnet` tent block; host `NuGet.Config` not granted |
| Answerer: v0.16.0 | tenter bump and fixture |
| Parent: opaque missing-layer rows | the two rows in `TestRunner_StartsSessionsInTenter` |
| Arbiter: `configengine.Set` in card 4 tests | `TestForAgent`, `TestCodeRunConfinement` |

No decision is left unbuilt. The D10 acceptance bullet asks for rows asserting the layer name and `shuttle.tenting`. Those assertions are absent, but the parent's opaque-error entry settles that, so it is not a finding.

**Findings:** none.

Tool calls: none; the inherited context was enough.
