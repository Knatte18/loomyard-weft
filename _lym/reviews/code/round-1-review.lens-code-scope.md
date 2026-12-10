```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal point or added decision that asks for it, and each decision to the changes that build it.

**Decisions → changes**

- **G1.** Ship the general orch rules in the shipped layer with target `orch-prompt`, each one short line. Built by C1.
- **G2.** Where lym's shipped text already says a rule, drop it. Built by C1, which leaves out the drops:
  - "Write every file in English" is already at `contracts/orchrole/orch-role.md:314`.
  - The "test" part of "Never run a test…" is already at `orch-role.md:301`.
  - "Without hub config" is already at `internal/heddleengine/board-policy.md:16`.
  - "Takes `speed`" is already at `board-policy.md:49`.
  - The orch note rule is already at `orch-role.md:349-350,355`.
- **G3.** The seven listed rules. Built by C1: six ship and "Write every file in English" is dropped under G2.
- **G4.** The four rules a board sync dropped. Built by C1: "trial or python" ships, and the rest are dropped under G2.
- **G5.** Ship `lym-quotes` with target `agents-file`, as one line. Built by C2.
- **G6.** Leave out the rule against "kort" and "logg". Nothing in the diff adds it, which is what the goal asks.
- **G7.** Remove the operator layer, its reading of `heddle.json` and the verbs' layer choice. Built by C5, C6 and C8.
- **G8.** After landing, the orch removes these rules from the hub's `orch-rules`. This is an action after landing, so no diff change is expected.
- **A1** (added after Discussion: the Haiku bound ships as worded, with a `Pattern-Departure` trailer). Built by C1 and the trailer on commit 5db5d3324.

**Changes → decisions**

- **C1.** `internal/heddleengine/shipped.json` adds `lym-orch-rules`. Traces to G1–G4 and A1.
- **C2.** `shipped.json` adds `lym-quotes`. Traces to G5.
- **C3.** `internal/heddleengine/store_test.go` gains two rows in `ShippedEntriesArePinned`. Forced by C1 and C2: the test pins the count of shipped entries.
- **C4.** `internal/heddleengine/render_test.go` adds `shippedOrchRulesText` and the orch passage expectations, including commit 21c738790. Forced by C1.
- **C5.** Removal in the heddleengine package: `operator.go` is deleted, and `shipped.go`, `render.go`, `orchprompt.go`, `overview.go`, `targetviews.go` and `doc.go` lose their operator-layer code and text. Traces to G7.
- **C6.** Removal in heddlecli: `cli.go`, `verbs.go` and `doc.go`. Traces to G7.
- **C7.** `cmd/lym/main.go` changes `NewRenderer()` to `Renderer{}`. Forced by C5.
- **C8.** `internal/areaengine/grants.yaml` drops the `operator-instructions` grant. Traces to G7, since the grant existed only for reading that `heddle.json`.
- **C9.** Text edits in `docs/overview.md`, `docs/reference/weaving-glossary.md`, `pattern/PATTERN-heddle-instructions.md` and section 1 of `placement-rules.md`. Forced by G7: each described the operator layer.
- **C10.** `placement-rules.md` section 2: the orch carrier line now names `orch-prompt` as a carrier for a shipped rule. Forced by C1. Without it, the placement rules would send a shipped orch rule only to `contracts/orchrole`, which contradicts what G1 asks for.
- **C11.** Test edits for the removal: `render_test.go` drops `OperatorEntriesRender…`, `cli_integration_test.go` rewrites its condition subtest on a repository entry, and `testmain_test.go` drops `hermeticOperatorLayer`. Forced by C5 and C6.
- **C12.** `contracts/orchrole/role-findings.md` changes "the role lym ships … operator's heddle layer" to "what lym ships". Forced by G7, because the old line named the operator layer. "What lym ships" is consistent with C10.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision that needs a diff change is built.

**Tool calls:** none. My inherited context already held the diff, the decision record, the board entry, `orch-role.md` and `board-policy.md`.

**Throwaway repositories created:** none.
