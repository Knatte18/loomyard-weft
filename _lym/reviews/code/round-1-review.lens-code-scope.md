```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to a goal point of the decision record.

**Decisions.** The record's `## Goal` is the board entry. The operator's `## Plan` replaces its manual steps. The record has no `Added after Discussion` entries.
- G0: measure a cold restore's sent bytes against `session_bytes`, and give hub, language, sent bytes, budget and a proposed `session_bytes` per language, for the hubs `lyt`, `cs` and `sbone`.
- P1: a lym verb or tier test runs one language's cold restore in a tent of its own, with an empty agent cache under a temporary directory and its own events file, and reads sent bytes per host.
- P2: no tent an agent runs in is loosened (no edit of `_tenter/`, no grant that widens agent reach, no approval step); if tenter cannot do this, stop and say so.
- P3: run it once per language of the table, on the hub's gate host, and commit a report under `docs/benchmarks/`.

**Changes and what they trace to**
- C1 — the `tent.restore` key in the language table (`languages.yaml`, `tent.go`, `langtable/doc.go`, the `langtable_test.go` rows, the `docs/languages.md` paragraph): traces to P1, since the verb needs each language's restore command. The test rows and the doc are forced by it.
- C2 — the `internal/restorebytes` package (`doc.go`, `measure.go`, `stage.go`, `events.go`, `testmain_test.go`, `events_test.go`): traces to P1 (in-process proxy, own events file, sum per host) and P2 (composed from tenter's Go package, no approval, no `_tenter/` read or written).
- C3 — the `lym machine restore-bytes` verb and its hidden stage (`machinecli/restorebytes.go`, `cli.go`, `machinecli/doc.go`, the `docs/overview.md` rows): traces to P1. The overview rows are forced.
- C4 — `RowTentSettings` and `ShippedAgentPolicy` in `internal/tenting` (`agentcache.go`, `policylag.go`, `tenting.go` doc lines): forced by C3, which needs the row settings in its own cache and the shipped policy. Hub starts still call through `tentSettings`, so behaviour there is unchanged.
- C5 — `restorebytes_integration_linux_test.go`: forced by C3; it is the verb's test.
- C6 — `docs/benchmarks/cold-restore-bytes.md`: traces to P3 and G0.
- C6a — the extra `loomyard` Go row and the second home in the report: trace to G0 and P3, since `lym-sandbox-onerepo` sends 0 bytes and gives no usable Go figure. Both are stated in the report's Method section, so this is not unrequested scope.
- C6b — the dotnet command `dotnet restore -m:1`, run in `dotnet/`, in place of the table's `dotnet restore LymCsharp.sln`: traces to P1. The Goal's table described the manual procedure that P1 replaces, and the row comment and commit message give the reason. Not a scope finding.

**Decisions and the changes that build them**
- G0: C6 gives hub, language, sent bytes, budget and a proposal per language. Built.
- P1: C1, C2, C3 and C4. Built.
- P2: C2 and C3. They read no hub's `_tenter/`, ask for no approval and leave the shipped policy unchanged. Built.
- P3: C6. Built only in part; see F1.

**Findings**

- F1 — LOW, class `scope`. Location: `docs/benchmarks/cold-restore-bytes.md:26`. P3 asks for each run "on the hub's gate host". The report names only `Machine \`neve\`` and never says that `neve` is the gate host of `lyt`, `cs` and `sbone`. The gate host is a per-hub setting, `beam.gate_host`, which is `local` or `farm` (`docs/gate-farm.md:236`, `:390`), so it could be a farm peer for any of these hubs. Evidence: the record's Plan point 3, and report line 26. Fix: state in the report that each hub's gate host is `neve`, with how that was read; or, if it is not, re-run on the right host or name the departure.

No unrequested-scope findings: every hunk traces to G0, P1, P2 or P3, or is forced by a change that does. No commit in the range carries a `Pattern-Departure:` trailer.

No throwaway repository created.

Tool calls:
1. grep for the gate-host notion in `docs/*.md` and for the machine claim in the report: the inherited context did not show how lym defines a hub's gate host.
