```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each hunk of the diff to the Goal points of the decision record and checked each Goal point for a change that builds it.

**Per change**

- **C1** — the gateslot key. `tierFile.Farm`, `Tier.NoFarm` and its doc, and the `decodeTier` mapping (`internal/gateslot/tiers.go:63-66,98,248`). Traces to G1.
- **C2** — the gatecli route. `farmRoute`'s `(!run.tier.NoFarm || e.request.host == beamsetting.GateHostFarm)` clause (`internal/gatecli/farmroute.go:117`). Traces to G1 and G2.
- **C3** — docs. The `farmRoute` doc comment, the routing paragraph in `internal/gatecli/doc.go:464-465`, `internal/gateslot/doc.go:150`, and the template's `More keys` sentence with its `farm` entry (`internal/gateslot/template.yaml:17`). C1 and C2 force these, since each one lists tier keys or the farm-routing conditions.
- **C4** — tests. The three new `TestFarmRoute` rows with the `hostFlag` column, and the `farm: false`/`NoFarm: true` addition to the every-key row of `TestLoadConfig`. C1 and C2 force these.
- **C5** — commit d3e20aaab, which re-wraps a gatecli doc comment one sentence per line. C3 forces it.

**Per decision** (decision record alone; the record has no `Added after Discussion` entries)

- **G1** — "A gate tier key, such as `farm: false`, keeps that tier's runs on the caller's machine whatever `beam.gate_host` says." Built by C1 and C2.
- **G2** — "`--host farm` still sends it." Built by C2.
- **G3** — "This hub sets it on tier0 and tier1, so only tier2 and above go to the farm." No change builds it.
- **G4** — Operator decision (2026-12-02): "Tier1 does not run on the farm." No change builds it: after this diff, tier1 still goes to the farm until G3's hub config write is made.

Every change traces to a decision, so the diff adds no unrequested scope.

**Findings**

1. MEDIUM · class `decision` · location `_lym/landing/summary.md` (`## Design decisions`)
   - **Summary:** No change builds G3 or the operator decision G4. The hub's `farm: false` on tier0 and tier1 is left as a later manual `lym config gate --set` that no one is recorded to perform, so tier1 still runs on the farm after this task lands.
   - **Evidence:**
     - The board entry `## Idea` ("This hub sets it on tier0 and tier1") and `## Operator decision (2026-12-02)` ("Tier1 does not run on the farm.") in `_lym/discussion/decision-record.md:20-26`.
     - The summary's `## Design decisions`: "The hub's own setting of `farm: false` on tier0 and tier1 is a hub config write, not part of this repository's diff… made… once a binary with this change is installed".
     - The hub gate config, `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/config/gate.yaml` (tiers at lines 5, 14, 27), is tracked in the `_bolt` repository, not in this worktree's repository.
     - The diff touches neither that file nor anything in it.
   - **Fix:** Leave the code in place and defer this to the run's parent. The write cannot land in this repository's diff. Strict loading means it also cannot be made before a binary with this change is installed. The parent should rule on how the operator decision gets carried out, for example as a follow-up board note or a post-landing step to set `tiers.tier0.farm=false` and `tiers.tier1.farm=false`.

Tool calls: none. Throwaway repositories created: none.
