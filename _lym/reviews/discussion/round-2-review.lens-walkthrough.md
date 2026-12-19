```yaml
lens: walkthrough
outcome: reported
```

I walked one concrete case through each decision of `decision-record.md`, step by step.

**Walkthrough list**
- **D1** (core with no I/O): case is the reset refusal "foreign branch", read as facts and decided in the core. Purpose met.
- **D2** (rules that move): case is violation classification over tracked or ignored paths; the core decides over a status the engine read. Purpose met.
- **D3** (no stand-in; tier0 `git_calls` 0): case is the tier0 whole-package call on the final tree, then the `--slug` read. Purpose **not met**: a carried call records no cost (F-W3).
- **D4** (one rig; fate of internal tier1 tests): case is `auditseverity_test.go` after the cut. Purpose **not met**: the test has no fate and still calls `gitwrapNewScratchRepo` (F-W4).
- **D5** (engine flows): case is the run-level flow through `realMasterStarter`. Purpose **not met**: the run never reaches a batch without an agent, and the runner sits on `shuttlefake` (F-W1).
- **D6** (CLI flows): case is the bracket flow's fix-plan step. Purpose **not met**: the step needs a fixer agent, met only by `shuttlefake.Reed` and a hand-written reply (F-W2).
- **D7** (deletion rule): case is a wording test of a refusal; the core row keeps the kind and the way-forward verb. Purpose met.
- **D8** (builder cap): case is `scankit.RequireFixtureBuilderCap` counting call sites into hubforge and gitkit after the cut. Purpose met.
- **D9** (figures): case is the before tier1 run of `websterengine` on the merge-base tree. Purpose partly met: the start-time evidence exposes a carried call, but the record gives no way to get a measured run (F-W3).
- **D10**: the case runs into the parent's F6 entry, which says no PATTERN entry is added. That conflict belongs to the interactions lens and the handler, so I did not walk it.
- **D11** (redundancy refresh): case is the stated command, run from the module root.
  - `splitPatterns` keeps `./`; `requireSameTags` sees `integration,tmux` equal to the header's tags.
  - `tierSelection` returns 0, so tier1 tests are reported as skipped (`testcover` `ReasonSkipped`).
  - The stderr line at `redundancy.go:274` prints for each package whose tier0 test count is above 0.
  - Purpose met.

**Findings**

- **F-W1 — BLOCKING, design, `_lym/discussion/decision-record.md#D5`**
  - Summary: the run-level flow cannot drive a run "across its batches and its gate". The real runner is built over stand-ins for `reedengine` and `claudeengine`, and with no agent the Master never calls begin-batch.
  - Evidence:
    - `internal/websterengine/runlevel_test.go:328-329` builds the runner with `shuttlefake.Reed` and `shuttlefake.EngineSet`.
    - `runlevel_test.go:40` says the starter exists "so a test reaches shuttle's own Start refusals".
    - `docs/research/no-fake-other-modules/webster-shed.md:10-11` classes `shuttlefake.Engine` and `shuttlefake.Reed` as stand-ins for `claudeengine` and `reedengine`.
    - `docs/research/no-fake-other-modules.md:25` says the LLM stand-in "does not exist yet".
  - Result: a new flow on this runner adds new uses of standing fakes, which `PATTERN-test-stand-ins` forbids ("No change adds a stand-in this rule forbids"). Batches and the gate stay unreached either way.
  - Fix: limit the run-level flow to what a real runner reaches with no agent (the refusals before the spawn and Start's own refusals), or drop it. Send the Master outcomes after the spawn to core rows. State which `shuttleengine` dependencies the flow may use.

- **F-W2 — BLOCKING, design, `_lym/discussion/decision-record.md#D6`**
  - Summary: the bracket flow's fix-plan and fix-verify steps spawn a fixer agent through `c.starter` and `c.reed`. Today they are reached only through `shuttlefake.Reed` and a hand-written reply file. D3 limits new uses for the engine's stand-ins only, so D6's new flow would add new uses of the CLI's.
  - Evidence:
    - `internal/webstercli/fixplan.go:22-33` wires `Starter`, `Reed` and `Stopper`.
    - `internal/webstercli/fixplan_test.go:35` writes the fixer's reply by hand.
    - `fixplan_test.go:50` sets `fx.Reed.Strands = nil` to make the strand gone.
    - `webster-shed.md:42` lists `verbsFakeMasterStarter` and `verbsDiedMaster`, and `:49` lists the fixer reply text; both are classed as stand-ins.
  - Fix: take fix-plan and fix-verify out of the D6 flow, or keep them only as standing tests. Extend D3's no-new-use rule and its acceptance criterion to the CLI's stand-ins: `shuttlefake` Reed and Engine, the verbs' master starters, and hand-written agent replies.

- **F-W3 — MEDIUM, design, `_lym/discussion/decision-record.md#D3`** (also affects D9)
  - Summary: the "read right after the call" can return an older record. A carried call writes a record with no `PackageCosts`, and the D3 tier0 call on a final tree that gates already passed is likely to be carried.
  - Evidence:
    - `internal/gatecli/run.go:745`: the carried record has no `PackageCosts`.
    - `internal/gatecli/report.go:328-331` builds the latest cost only from records' `PackageCosts`.
    - `lym gate test --help` shows `--no-carry`, which `changesCost` does not treat as a cost flag, so the ratchet stays on.
  - Result: D3's criterion has no start-time evidence, so a zero from an earlier tree could pass it. D9's before run can also come back carried, with no way forward named.
  - Fix: name `--no-carry` on both the D3 and D9 calls. In D3, also require that the latest cost's `measured` time equals the call's start time.

- **F-W4 — MEDIUM, consistency, `_lym/discussion/decision-record.md#D4`**
  - Summary: `auditseverity_test.go` is not in D4's list of internal tier1 tests. It is in `package websterengine`, runs at tier1 and calls `gitwrapNewScratchRepo`, so the sentence "once they are gone, no test but the wrapper's boundary tests calls `gitwrapNewScratchRepo`" is false, and the D4 acceptance criterion fails.
  - Evidence: `internal/websterengine/auditseverity_test.go:5`, `:21-23` and `:156`.
  - Fix: replace the list with the rule "every `package websterengine` tier1 test outside `gitwrap_test.go` and `gitwrap_unix_test.go`". `TestClassifyViolation`'s rule then becomes a D2 core row, and its git read moves into a step of a flow.

**Tool calls**
1. `gatecli/run.go` `reportCarried`, and a grep of `webstercli` for starters: to confirm that a carried record holds no costs and to find which CLI verbs spawn agents.
2. A grep of `fixplan.go` and `fixplan_test.go` for starter and runner use: to see how fix-plan reaches an agent.
3. `fixplan.go:10-40` and `fixplan_test.go:16-60`: to see the verb's wiring and the stand-ins its test uses.

I created no throwaway repositories.
