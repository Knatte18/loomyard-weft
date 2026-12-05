```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal points and the record's `Added after Discussion` entries.

**Decisions and the changes that build them**

| Decision | Changes that build it |
|---|---|
| Goal · Takes, the piecer-shaped code | `internal/dobbyengine/triageagent.go` (new), the `State.TriageAgent` field, the `Geometry.TriageRecord` and `TriageAgentDir` fields, the `TriageDeps.Agent` seam, the `triageAgentFailures` episode in `loop.go`. The conclusion runs as its own `concludeTriageAgent` call at the head of `runTriage`, before the adopt-hold return, so an adopt hold does not skip it, as D6 asks. |
| Goal · Takes, seams wired in beamcli | `dobbyTriageAgentDeps`, `runnerAgentShuttle.StartNamed`, the new `dirs` parameter on `hubTriageDeps`. |
| Goal · Takes, keys declared and defaulted, left out of run settings and of the config-change notice | `beamsetting` keys, `dobbyengine/config.go` and `template.yaml`, `landingshed/finalize.go` `unnamedBeamKeys`. The keys are not added to `TaskKeys`. |
| Goal · Takes, the role in agentconfig and the parity producer table | `agentconfig` `RoleTriage` and `template.yaml` skills, the `shuttleparity` producer `buildTriageAgent`. |
| Goal · Takes, no context cap | `TriageAgentSpec` sets no `ContextCap`. |
| Goal · Takes, D5's record clause: written at the start, removed at the conclusion | `boardengine.StartTriageRecord` and `RemoveTriageRecord`, the `hubgeom` geometry fields. |
| Goal · Delivers, start at `full`, one per dobby, `LineOwed` kept, failed start or missing seam posts | The `postTriage` branch, `triageAgentTakes`, `startTriageAgent`. |
| Goal · Delivers, the settle as one `lym-settle` event at the line's level, the hand-on posted until it posts | `settleTriageAgent`, the `deliversBatchedAt` split in `reportflush.go`, `oweTriageHandOn` and `postTriageHandOn`. |
| Goal · Delivers and Exports, the three `stopclass` rows | `stopclass/actions.go` and its test rows. |
| Goal · Delivers, `triage` among the deciding callers | `hubevents/importance.go`, its doc, the test row. |
| Goal · Delivers and Exports, the stencil | `beam-template-triage-agent.md` and its `stencils.go` registry entries. |
| Goal · Delivers, the orch texts, overview and glossary | `role-autonomy.md`, `role-triage.md`, `docs/overview.md`, `glossary.md`. |
| Added · agent leaves its tasks draft; orch sets `depends_on` and releases | The stencil's step 4, the darn row text "releasing none", the `role-autonomy.md` and `docs/overview.md` wording. |
| Added · a create write refuses a removed note carrying `outsider_text` | No diff hunk. The guard at the review base already refuses it: `judgeTriageRemove` at `internal/boardengine/triageguard.go:178` and `judgeTriageCreate` at `:196`. The entry delivers that guard through Takes ("the triage strand's board guard in force"), so it counts as built. |
| Added · arbiter's one-write release | Withdrawn by the next entry. No change, and none is wanted. |
| Added · path (c) stands | No release anywhere in the diff. Built. |

**Changes forced by a traced change**

- The `runnerAgentShuttle.Start` delegation and the lowered file-length ratchet entry for `dobbydeps.go` (forced by `StartNamed`).
- The `triageItems` extraction (forced by the prompt's listing).
- The `hubTriageDeps` call sites in `dobbyintake_integration_test.go` (forced by the new signature).
- The `dobbyengine/doc.go` and `beamcli/doc.go` paragraphs (the docs made stale).
- The `PATTERN-lym-files.md` line "and its attempts" (a rule document made stale by the new `.lym/beam/triage-agent/` directory).
- The config test row (forced by the new keys).

**Changes that trace to no decision**

The stencil's widened refusal list, below.

## Findings

1. **MEDIUM · scope** · `contracts/stencils/beam/beam-template-triage-agent.md:57-58` (diff 003, lines 57-58)
   - **Summary:** the stencil widens the refusals the agent settles itself beyond what D4 allows.
     D4 names two: a note that no longer loads reports `gone`, and a note carrying `outsider_text` reports `waits`.
     Every other refused write it needs is an escalation ("when a write it needs is refused").
     The stencil also settles a note the board refuses because it "is parked or carries `depends_on`" by reporting it `waits`, and narrows escalation to "other than the two refusals above".
     That sentence now covers four cases, which makes it inconsistent too.
   - **Effect:** a note already carrying `depends_on` is quietly marked seen on a settle instead of going to the orch.
     The record never licenses this.
   - **Evidence:** decision record D4, `_lym/discussion/decision-record.md:100-103`; stencil lines 55-60 in diff 003.
     The guard's `triageWaitsRefusal` for "is parked" and "carries depends_on" (`triageguard.go:193-200`) is in the base code, not the decision.
   - **Fix:** settle only the two refusals D4 names, and escalate a parked-note or `depends_on` refusal.
     A parked note is already skipped at read time by step 1.

No other unrequested change, and no Goal point or standing added entry left without a change.

Tool calls: none. I created no throwaway repository.
