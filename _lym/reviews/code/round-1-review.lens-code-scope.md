```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal point or `Added after Discussion` entry that asks for it, and each decision to the changes that build it.

**Changes → decision**

- **C1** `internal/stopclass/actions.go`: `ActionPiecerStart` plus the five verb rows, with their rows in `stopclass_test.go`. Traces to G1, the start, and G4, where each verb asks its settlement-table row.
- **C2** `internal/dobbyengine/piecer.go`, with its hooks in `runnotice.go` and `severe.go`, the `State.Piecers` field, the `loop.go` tick step, `PiecerDirName` in `geometry.go` and `hubgeom/dobbygeom.go`. Traces to G1 (one cold piecer per stop), G2 (stale-stop drop), G5 (hand-on to the orch, halt and question stalls excluded) and G6 (lym-settle event, actor piecer).
- **C3** The `beam.piecer` and `beam.piecer_timeout_min` keys: `beamsetting.go`, `dobbyengine/config.go`, `config_test.go`, `dobbyengine/template.yaml`. Traces to G3 and the model-key export. The timeout key is forced by the cold-agent spawn path, since every shuttle spec carries a timeout.
- **C4** `agentconfig` `RolePiecer` and its empty skills row. Traces to the Exports line, "the piecer role", and to the entry "The tackler and the piecer stay two roles".
- **C5** `beam-template-piecer.md` and its `stencils.go` registry entries. Traces to the stencil export and to G5's limits.
- **C6** `role-autonomy.md`, the "Who takes each call at full" table and the chase paragraph. Traces to G7 and the entry "D4's extra-round judgement is the arbiter's; D9 seats the calls by role".
- **C7** `beamcli/dobbyagents.go` `dobbyPiecerDeps` and the `Piecer:` line in `dobbydeps.go`. Traces to G1 wiring.
- **C8** The describer's wiring moves from `dobbydeps.go` to `dobbyagents.go`, and the `cmd/lym/filelength_test.go` ratchet drops from 1565 to 1497. Forced by C7: `dobbydeps.go` is on the ratchet at 1565 and may only shrink (PATTERN-file-length), so the one-line `Piecer:` addition needed lines moved out. No finding.
- **C9** `shuttleparity/producers_test.go` `buildPiecer`. Forced by PATTERN-engine-parity for a new spawned role.
- **C10** `docs/overview.md`: the piecer paragraph and the autonomy-table rows. Forced, since the overview block must equal the rendered settlement table.
- **C11** `dobbyengine/doc.go` piecer section and the `seam_enforcement_test.go` `agentname` import. Forced by C2.

**Decision → changes**

- G1, one cold piecer per run notice or chase at full: C1, C2, C7.
- G2, drop a stale stop before the piecer starts: C2 (`stopMovedOn` in `offerPiecer`).
- G3, model as a config key read by the dobby, default Haiku under 100k context, Sonnet by config: C3 and C2 (`startPiecer` reads `cfg.Piecer` at each start). "Under 100k context" is not built; see F1.
- G4, the five verbs, each asking its row: C1, and C2 `piecerVerbsAt`.
- G5, no content or design call, escalate on doubt or cross-run stops, no stop the arbiter could not settle: C5 stencil, C2 `piecerStallKinds` excludes halt and question stalls.
- G6, hub event with actor piecer and class lym-settle: C2 `recordPiecerSettle`.
- G7, D9 seating in `role-autonomy.md`: C6.
- Exports, the piecer role, its stencil and its model key: C4, C5, C3.
- Added "parent's directions frame the design": framing only, nothing to build.
- Added "D5 and D6 stand", "D5 stands", "D6 unnamed writer block", "D7 stands", "D8 digest" (both entries), "notes full autonomy skips", "D3 stands" (arbiter and tackler parts), "D4 piecer judges" (replaced later), "F10 triage agent out of scope": none. Each is outside this part's Goal "Takes" line, which names only D1's piecer and D9's seating. Not a finding.
- Added "D1: run notices and chases go to a cold piecer": C1–C7.
- Added "D3: every call names its agent": the piecer half is built by C2 (`Actor: agentname.RolePiecer`).
- Added "D4's extra-round judgement is the arbiter's; D9 seats by role": C6 seats the arbiter on the extra round and the piecer on run notices and chases, as that entry gives them.
- Added "tackler and piecer stay two roles": C4 adds a separate role. The piecer uses the same `AgentShuttle` spawn path as the dobby's other cold agents (`dobbyagents.go`), and its model key has the same single model-spec form as `shed.tackler`.
- Added "knock-off replaces severe halt": not built by this diff. The rename is outside this part's Takes line, and the repo-wide term is still "severe halt" (`glossary.md:38`). C6's seating row says "severe halt classification" where the D9 entry says "knock-off classification". The handler should judge that wording; under this lens it is not a scope finding.

**Findings**

- **F1.** LOW, class `scope`, `internal/dobbyengine/template.yaml` `piecer:` (with `piecer.go` `startPiecer`).
  - Summary: G3's "default Haiku 5.5 under 100k context" is only half built. The default is the `haiku` alias, and nothing in the code or config bounds the piecer's context. The bound exists only as the stencil's advice to "read at most a few files".
  - Evidence: `internal/modelspec/registry.go:22` maps `"haiku"` to `{Engine: "claude", Model: "haiku"}` with no context parameter, and a search of `internal/shuttleengine` and `internal/agentconfig` finds no context-window setting. `_lym/landing/summary.md` says this under "Design decisions": "'Haiku under 100k context' has no model-spec parameter to pin it".
  - Fix: Building a context cap would widen scope beyond this part. Either the template comment and stencil state the intended bound explicitly, or the parent rules that the stencil's reading limit satisfies the point.

No other unrequested change and no other unbuilt Goal point.

Tool calls:
1. Searched `internal/shuttleengine` and `internal/agentconfig` for a context-window parameter, and `internal` for the `haiku` alias definition. The manifest had nothing on how model-specs resolve, which G3's "under 100k context" needed.

No throwaway repository created.
