```yaml
lens: code-scope
outcome: reported
```

I reviewed the code-scope lens: I mapped each change in the diff to a goal point of the board entry and each goal point to the changes that build it.

**Decisions.** There is no plan, and the record has no `Added after Discussion` entries.
- **G1:** route a question the answerer may never settle, such as a raddle approval, straight to the orch.
- **G2:** send the orch one item per question, not a run post beside it.

**Per change**
- **C1, relay routing.** A raddle sender's question skips the answerer (`internal/relayengine/answerer.go` `answererMaySettle` and its guard in `offerAnswerer`, `answerer_test.go` raddle block). Traces to G1.
- **C2, new `agentname.RoleRaddle` constant, and `raddleRole` in `internal/loomengine/raddletable.go:21` now uses it.** Forced by C1: the relay needs the role name, and PATTERN-code-conventions keeps one named constant.
- **C3, parent-mode `raddle-propose` posts no waiting notice, and `raddle-approve` no longer requires one there.** Covers `internal/loomcli/raddleverbs.go` code, doc comments and cobra long text, plus `raddleverbs_test.go`. Traces to G2.
- **C4, parent-mode rules text in `raddleModeRules`** (`internal/loomengine/raddletable.go`). Forced by C3: the old text said propose tells the parent.
- **C5, the answerer stencil drops its raddle hand-on rule** (`contracts/stencils/autonomy/autonomy-answerer.md`). Forced by C1.
- **C6, `orch-role.md` opens `role-raddle-split.md` on a raddle agent's question.** The approval part of `role-raddle-split.md` is rewritten to match. Forced by C3: the parent-mode "waits for your approval" line that used to open the file no longer exists.
- **C7, `role-raddle-split.md` gains a "second ask" paragraph** on record changes through `lym loom decision add|replace --by parent`. Forced by C1/C6: the file now opens on every raddle question, so it must say how to handle the non-approval asks that used to reach the orch through the answerer. No finding, though it is the edge of scope.
- **C8, `docs/overview.md` and `internal/relayengine/doc.go`.** Forced doc updates for C1 and C3.

**Per decision**
- G1: built by C1 and C2, with C5, C6 and C7 following from it.
- G2: built by C3, with C4 and C8 following from it.

**Findings**

1. **LOW, class `scope`, at `internal/relayengine/answerer.go:212` (`answererMaySettle`).** G1 is a general rule ("a question the answerer may never settle, such as a raddle approval"), but the diff covers only raddle senders.
   - Evidence: other run agents also ask the parent for record changes the answerer cannot make. `internal/loomshed/redfirstgate.go:285` tells an agent to post `lym creel post --parent --expect-reply` asking the parent to record a decision. Such a question still goes to an answerer first, and the answerer can only hand it on.
   - `_lym/landing/summary.md` (Design decisions) explains keying on the sender's role, but not that the rule stops at raddle.
   - Fix: either say in the summary that the routing covers only raddle senders and leaves other never-settleable asks, such as a red-first record request, to a board note; or widen the guard.

No other change lacks a trace, and every decision has changes that build it.

Tool calls:
1. Grepped `internal` Go files for "waits for" and "expect-reply" to find other run-post-beside-ask pairs and other parent asks the answerer cannot settle (G1/G2 generality); the manifest covered only the raddle paths.

No throwaway repositories were created.
